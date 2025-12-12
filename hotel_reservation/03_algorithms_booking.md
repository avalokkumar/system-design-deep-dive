# Booking Algorithms - Hotel Reservation System

## Overview

This document covers the booking workflow, concurrency control, double-booking prevention, and reservation management.

---

## Booking Flow

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant U as User
    participant API as API Server
    participant INV as Inventory Service
    participant REDIS as Redis Lock
    participant DB as PostgreSQL
    participant PAY as Payment Service
    participant NOTIFY as Notification
    
    U->>API: Create Booking Request
    API->>INV: Check Availability
    INV->>REDIS: Get cached availability
    REDIS-->>INV: Available
    
    API->>REDIS: Acquire distributed lock
    REDIS-->>API: Lock acquired
    
    API->>DB: BEGIN TRANSACTION
    API->>DB: SELECT inventory FOR UPDATE
    DB-->>API: Current inventory
    
    alt Inventory Available
        API->>DB: Decrement inventory
        API->>DB: Insert reservation
        API->>DB: COMMIT
        
        API->>PAY: Process payment
        PAY-->>API: Payment success
        
        API->>DB: Update status = confirmed
        API->>REDIS: Update inventory cache
        API->>REDIS: Release lock
        
        API->>NOTIFY: Send confirmation
        API-->>U: Booking confirmed
    else Inventory Not Available
        API->>DB: ROLLBACK
        API->>REDIS: Release lock
        API-->>U: Room not available
    end
```

---

## Double-Booking Prevention

### The Problem

Two users trying to book the last available room at the same time:

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
sequenceDiagram
    participant U1 as User 1
    participant U2 as User 2
    participant DB as Database
    
    Note over DB: Available rooms = 1
    
    U1->>DB: Read available = 1 ✓
    U2->>DB: Read available = 1 ✓
    U1->>DB: Book room (available = 0)
    U2->>DB: Book room (available = -1) ❌
    
    Note over DB: DOUBLE BOOKING!
```

### Solution 1: Pessimistic Locking

Lock the row during the entire transaction.

```python
async def create_booking_pessimistic(
    db: AsyncSession,
    booking_data: dict
) -> Reservation:
    """
    Create booking using pessimistic locking.
    Locks inventory rows during transaction.
    """
    async with db.begin():
        # Lock inventory rows for all dates
        inventory_rows = await db.execute(
            select(RoomInventory)
            .where(
                RoomInventory.room_type_id == booking_data['room_type_id'],
                RoomInventory.date >= booking_data['check_in'],
                RoomInventory.date < booking_data['check_out']
            )
            .with_for_update()  # FOR UPDATE lock
        )
        inventory = inventory_rows.scalars().all()
        
        # Check availability
        for inv in inventory:
            if inv.available_rooms < booking_data['rooms']:
                raise RoomNotAvailableError(
                    f"No availability on {inv.date}"
                )
        
        # Decrement inventory
        for inv in inventory:
            inv.booked_rooms += booking_data['rooms']
        
        # Create reservation
        reservation = Reservation(**booking_data)
        db.add(reservation)
        
        # Create room date records
        for inv in inventory:
            room_date = ReservationRoomDate(
                reservation_id=reservation.id,
                room_type_id=inv.room_type_id,
                date=inv.date,
                rooms=booking_data['rooms'],
                rate=get_rate(inv.room_type_id, inv.date)
            )
            db.add(room_date)
        
        await db.commit()
        return reservation
```

**Pros:** Strong consistency guarantee  
**Cons:** Lower throughput, potential deadlocks

### Solution 2: Optimistic Locking

Use version numbers to detect conflicts.

```python
async def create_booking_optimistic(
    db: AsyncSession,
    booking_data: dict
) -> Reservation:
    """
    Create booking using optimistic locking.
    Uses version column to detect conflicts.
    """
    max_retries = 3
    
    for attempt in range(max_retries):
        try:
            async with db.begin():
                # Read inventory with versions
                inventory_rows = await db.execute(
                    select(RoomInventory)
                    .where(
                        RoomInventory.room_type_id == booking_data['room_type_id'],
                        RoomInventory.date >= booking_data['check_in'],
                        RoomInventory.date < booking_data['check_out']
                    )
                )
                inventory = inventory_rows.scalars().all()
                
                # Check availability
                for inv in inventory:
                    if inv.available_rooms < booking_data['rooms']:
                        raise RoomNotAvailableError()
                
                # Update with version check
                for inv in inventory:
                    result = await db.execute(
                        update(RoomInventory)
                        .where(
                            RoomInventory.id == inv.id,
                            RoomInventory.version == inv.version  # Optimistic check
                        )
                        .values(
                            booked_rooms=inv.booked_rooms + booking_data['rooms'],
                            version=inv.version + 1
                        )
                    )
                    
                    if result.rowcount == 0:
                        raise OptimisticLockError()
                
                # Create reservation
                reservation = Reservation(**booking_data)
                db.add(reservation)
                
                await db.commit()
                return reservation
                
        except OptimisticLockError:
            if attempt == max_retries - 1:
                raise ConflictError("Unable to complete booking, please retry")
            await asyncio.sleep(0.1 * (attempt + 1))  # Backoff
```

**Pros:** Higher throughput, no blocking  
**Cons:** May need retries on conflict

### Solution 3: Distributed Lock (Redis)

```python
import redis
import uuid
from contextlib import asynccontextmanager


class DistributedLock:
    """
    Redis-based distributed lock for booking.
    """
    
    def __init__(self, redis_client: redis.Redis):
        self.redis = redis_client
        self.lock_ttl = 30  # seconds
    
    @asynccontextmanager
    async def acquire(self, resource_id: str):
        """Acquire lock for a resource."""
        lock_key = f"lock:booking:{resource_id}"
        lock_value = str(uuid.uuid4())
        
        # Try to acquire lock
        acquired = await self.redis.set(
            lock_key,
            lock_value,
            nx=True,  # Only set if not exists
            ex=self.lock_ttl
        )
        
        if not acquired:
            raise LockNotAcquiredError(f"Resource {resource_id} is locked")
        
        try:
            yield
        finally:
            # Release lock (only if we own it)
            await self._release_lock(lock_key, lock_value)
    
    async def _release_lock(self, key: str, value: str):
        """Release lock using Lua script for atomicity."""
        lua_script = """
        if redis.call("get", KEYS[1]) == ARGV[1] then
            return redis.call("del", KEYS[1])
        else
            return 0
        end
        """
        await self.redis.eval(lua_script, 1, key, value)


async def create_booking_with_lock(
    booking_data: dict,
    lock: DistributedLock,
    db: AsyncSession
) -> Reservation:
    """Create booking with distributed lock."""
    
    # Lock key based on room type and dates
    lock_key = f"{booking_data['room_type_id']}:{booking_data['check_in']}:{booking_data['check_out']}"
    
    async with lock.acquire(lock_key):
        # Now we have exclusive access
        return await create_booking_pessimistic(db, booking_data)
```

### Solution 4: Database Constraints

Use unique constraints as a safety net.

```sql
-- Ensure no overbooking via constraint
ALTER TABLE room_inventory 
ADD CONSTRAINT positive_availability 
CHECK (total_rooms - booked_rooms - blocked_rooms >= 0);

-- Unique constraint on reservation per date
CREATE UNIQUE INDEX idx_no_double_book 
ON reservation_room_dates (room_type_id, date, room_number)
WHERE room_number IS NOT NULL;
```

---

## Hybrid Approach (Recommended)

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Layer 1: Redis Lock"
        L1[Distributed Lock<br/>Coarse-grained]
    end
    
    subgraph "Layer 2: Optimistic Lock"
        L2[Version Check<br/>Fine-grained]
    end
    
    subgraph "Layer 3: DB Constraint"
        L3[CHECK Constraint<br/>Last resort]
    end
    
    L1 --> L2 --> L3
    
    style L1 fill:#3b82f6,stroke:#60a5fa,color:#ffffff
    style L2 fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
    style L3 fill:#ef4444,stroke:#f87171,color:#ffffff
```

```python
async def create_booking_hybrid(
    booking_data: dict,
    lock: DistributedLock,
    db: AsyncSession
) -> Reservation:
    """
    Hybrid approach: Redis lock + Optimistic locking + DB constraint.
    """
    lock_key = f"{booking_data['room_type_id']}:{booking_data['check_in']}"
    
    # Layer 1: Distributed lock
    async with lock.acquire(lock_key):
        
        # Layer 2: Optimistic locking in transaction
        async with db.begin():
            inventory = await get_inventory_with_version(
                db, booking_data
            )
            
            for inv in inventory:
                if inv.available_rooms < booking_data['rooms']:
                    raise RoomNotAvailableError()
            
            # Update with version check
            for inv in inventory:
                result = await db.execute(
                    update(RoomInventory)
                    .where(
                        RoomInventory.id == inv.id,
                        RoomInventory.version == inv.version
                    )
                    .values(
                        booked_rooms=inv.booked_rooms + booking_data['rooms'],
                        version=inv.version + 1
                    )
                )
                
                # Layer 3: DB constraint will catch any edge case
                if result.rowcount == 0:
                    raise OptimisticLockError()
            
            reservation = Reservation(**booking_data)
            db.add(reservation)
            
            await db.commit()
            
    return reservation
```

---

## Reservation State Machine

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
stateDiagram-v2
    [*] --> Pending: Create
    
    Pending --> Reserved: Inventory locked
    Pending --> Expired: Timeout (15 min)
    
    Reserved --> PaymentPending: Submit payment
    Reserved --> Cancelled: User cancel
    
    PaymentPending --> Confirmed: Payment success
    PaymentPending --> PaymentFailed: Payment declined
    
    PaymentFailed --> PaymentPending: Retry
    PaymentFailed --> Cancelled: Max retries
    
    Confirmed --> Modified: Change dates/rooms
    Confirmed --> Cancelled: Cancel (refund)
    Confirmed --> CheckedIn: Guest arrival
    Confirmed --> NoShow: No arrival
    
    CheckedIn --> CheckedOut: Departure
    
    Modified --> Confirmed: Modification complete
    
    Cancelled --> [*]
    CheckedOut --> [*]
    NoShow --> [*]
    Expired --> [*]
```

### State Transitions

```python
from enum import Enum
from typing import Optional


class ReservationStatus(str, Enum):
    PENDING = "pending"
    RESERVED = "reserved"
    PAYMENT_PENDING = "payment_pending"
    CONFIRMED = "confirmed"
    CANCELLED = "cancelled"
    CHECKED_IN = "checked_in"
    CHECKED_OUT = "checked_out"
    NO_SHOW = "no_show"
    EXPIRED = "expired"


VALID_TRANSITIONS = {
    ReservationStatus.PENDING: [
        ReservationStatus.RESERVED,
        ReservationStatus.EXPIRED
    ],
    ReservationStatus.RESERVED: [
        ReservationStatus.PAYMENT_PENDING,
        ReservationStatus.CANCELLED
    ],
    ReservationStatus.PAYMENT_PENDING: [
        ReservationStatus.CONFIRMED,
        ReservationStatus.CANCELLED
    ],
    ReservationStatus.CONFIRMED: [
        ReservationStatus.CANCELLED,
        ReservationStatus.CHECKED_IN,
        ReservationStatus.NO_SHOW
    ],
    ReservationStatus.CHECKED_IN: [
        ReservationStatus.CHECKED_OUT
    ]
}


class ReservationStateMachine:
    """Manage reservation state transitions."""
    
    def __init__(self, reservation: Reservation):
        self.reservation = reservation
    
    def can_transition(self, new_status: ReservationStatus) -> bool:
        """Check if transition is valid."""
        current = ReservationStatus(self.reservation.status)
        valid_next = VALID_TRANSITIONS.get(current, [])
        return new_status in valid_next
    
    async def transition(
        self,
        new_status: ReservationStatus,
        db: AsyncSession,
        reason: Optional[str] = None
    ):
        """Execute state transition."""
        if not self.can_transition(new_status):
            raise InvalidTransitionError(
                f"Cannot transition from {self.reservation.status} to {new_status}"
            )
        
        old_status = self.reservation.status
        self.reservation.status = new_status.value
        
        # Handle side effects
        if new_status == ReservationStatus.CANCELLED:
            await self._handle_cancellation(db, reason)
        elif new_status == ReservationStatus.CONFIRMED:
            await self._handle_confirmation(db)
        
        # Log transition
        await self._log_transition(db, old_status, new_status, reason)
        
        await db.commit()
    
    async def _handle_cancellation(self, db: AsyncSession, reason: str):
        """Release inventory on cancellation."""
        # Restore inventory
        await db.execute(
            update(RoomInventory)
            .where(
                RoomInventory.room_type_id == self.reservation.room_type_id,
                RoomInventory.date >= self.reservation.check_in,
                RoomInventory.date < self.reservation.check_out
            )
            .values(
                booked_rooms=RoomInventory.booked_rooms - self.reservation.rooms_booked
            )
        )
        
        self.reservation.cancelled_at = datetime.utcnow()
        self.reservation.cancellation_reason = reason
    
    async def _handle_confirmation(self, db: AsyncSession):
        """Finalize booking on confirmation."""
        self.reservation.confirmed_at = datetime.utcnow()
```

---

## Cancellation Policy

```python
from dataclasses import dataclass
from datetime import datetime, timedelta
from decimal import Decimal


@dataclass
class CancellationPolicy:
    policy_type: str  # 'free', 'flexible', 'moderate', 'strict', 'non_refundable'
    free_cancellation_hours: int
    penalty_percent: int
    
    
POLICIES = {
    'free': CancellationPolicy('free', 24, 0),
    'flexible': CancellationPolicy('flexible', 24, 0),
    'moderate': CancellationPolicy('moderate', 48, 50),
    'strict': CancellationPolicy('strict', 72, 100),
    'non_refundable': CancellationPolicy('non_refundable', 0, 100)
}


def calculate_refund(
    reservation: Reservation,
    cancellation_time: datetime
) -> Decimal:
    """Calculate refund amount based on policy."""
    
    policy = POLICIES.get(reservation.cancellation_policy, POLICIES['moderate'])
    
    check_in_datetime = datetime.combine(
        reservation.check_in, 
        datetime.min.time()
    )
    
    hours_until_checkin = (check_in_datetime - cancellation_time).total_seconds() / 3600
    
    if hours_until_checkin >= policy.free_cancellation_hours:
        # Full refund
        return reservation.total_amount
    else:
        # Apply penalty
        penalty = reservation.total_amount * Decimal(policy.penalty_percent) / 100
        return reservation.total_amount - penalty
```

---

## Overbooking Strategy

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Overbooking Logic"
        ROOMS[Physical Rooms: 100]
        CANCEL[Expected Cancellations: 5%]
        NOSHOW[Expected No-shows: 3%]
        SELL[Sellable Rooms: 108]
    end
    
    ROOMS --> CANCEL
    CANCEL --> NOSHOW
    NOSHOW --> SELL
    
    style SELL fill:#f59e0b,stroke:#fbbf24,color:#000000
```

```python
def calculate_overbooking_limit(
    physical_rooms: int,
    historical_cancellation_rate: float,
    historical_noshow_rate: float,
    risk_tolerance: float = 0.01  # 1% chance of walking guest
) -> int:
    """
    Calculate how many rooms to oversell.
    Based on historical data and risk tolerance.
    """
    import scipy.stats as stats
    
    # Expected number of rooms that won't be used
    expected_unused = physical_rooms * (
        historical_cancellation_rate + historical_noshow_rate
    )
    
    # Standard deviation (binomial)
    std_dev = (physical_rooms * 
               (historical_cancellation_rate + historical_noshow_rate) * 
               (1 - historical_cancellation_rate - historical_noshow_rate)) ** 0.5
    
    # Calculate safe overbooking amount
    # We want P(actual_shows > physical_rooms) < risk_tolerance
    z_score = stats.norm.ppf(1 - risk_tolerance)
    
    safe_oversell = int(expected_unused - z_score * std_dev)
    
    return max(0, safe_oversell)
```

---

## Next Steps

Continue to **[03_algorithms_pricing.md](./03_algorithms_pricing.md)** for pricing algorithms.
