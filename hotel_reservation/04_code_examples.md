# Code Examples - Hotel Reservation System

## Overview

This document provides production-ready code examples for implementing a hotel reservation system.

---

## Booking Service

### FastAPI Booking API

```python
from fastapi import FastAPI, HTTPException, Depends, BackgroundTasks
from pydantic import BaseModel, Field
from datetime import date, datetime
from decimal import Decimal
from typing import Optional, List
from uuid import UUID, uuid4
import asyncio

app = FastAPI(title="Hotel Booking Service")


# Models
class GuestDetails(BaseModel):
    first_name: str
    last_name: str
    email: str
    phone: Optional[str] = None
    country: str = "US"


class BookingRequest(BaseModel):
    hotel_id: str
    room_type_id: str
    rate_plan_id: str
    check_in: date
    check_out: date
    rooms: int = 1
    adults: int = 2
    children: int = 0
    guest_details: GuestDetails
    special_requests: Optional[str] = None
    promo_code: Optional[str] = None


class BookingResponse(BaseModel):
    booking_id: str
    confirmation_code: str
    status: str
    hotel_name: str
    room_type: str
    check_in: date
    check_out: date
    total_amount: Decimal
    currency: str


# Dependencies
async def get_db():
    async with AsyncSession() as session:
        yield session


async def get_redis():
    return redis_client


async def get_lock_manager(redis=Depends(get_redis)):
    return DistributedLock(redis)


# Endpoints
@app.post("/api/v1/bookings", response_model=BookingResponse)
async def create_booking(
    request: BookingRequest,
    background_tasks: BackgroundTasks,
    db: AsyncSession = Depends(get_db),
    lock_manager: DistributedLock = Depends(get_lock_manager)
):
    """Create a new hotel reservation."""
    
    # Validate dates
    if request.check_in >= request.check_out:
        raise HTTPException(400, "Check-out must be after check-in")
    
    if request.check_in < date.today():
        raise HTTPException(400, "Check-in cannot be in the past")
    
    nights = (request.check_out - request.check_in).days
    
    # Calculate rates
    pricing_ctx = PricingContext(
        room_type_id=request.room_type_id,
        hotel_id=request.hotel_id,
        date=request.check_in,
        base_rate=await get_base_rate(db, request.room_type_id),
        occupancy_percent=await get_occupancy(db, request.room_type_id, request.check_in),
        lead_days=(request.check_in - date.today()).days,
        day_of_week=request.check_in.weekday(),
        is_holiday=is_holiday(request.check_in),
        competitor_avg_rate=None,
        length_of_stay=nights
    )
    
    rate_per_night = pricing_engine.calculate_rate(pricing_ctx)
    subtotal = rate_per_night * nights * request.rooms
    
    # Apply promo code
    discount = Decimal('0')
    if request.promo_code:
        promo = await get_promotion(db, request.promo_code)
        if promo:
            valid, error = promotion_engine.validate_promotion(promo, request.dict())
            if valid:
                discount = promotion_engine.apply_promotion(promo, subtotal, nights)
    
    # Calculate taxes
    taxes = tax_calculator.calculate(rate_per_night, nights, request.rooms)
    
    total_amount = subtotal - discount + taxes['total']
    
    # Create booking with locking
    lock_key = f"{request.room_type_id}:{request.check_in}:{request.check_out}"
    
    try:
        async with lock_manager.acquire(lock_key):
            booking = await create_booking_with_lock(
                db=db,
                booking_data={
                    'hotel_id': request.hotel_id,
                    'room_type_id': request.room_type_id,
                    'rate_plan_id': request.rate_plan_id,
                    'check_in': request.check_in,
                    'check_out': request.check_out,
                    'rooms_booked': request.rooms,
                    'adults': request.adults,
                    'children': request.children,
                    'guest_first_name': request.guest_details.first_name,
                    'guest_last_name': request.guest_details.last_name,
                    'guest_email': request.guest_details.email,
                    'guest_phone': request.guest_details.phone,
                    'room_rate': subtotal,
                    'discount_amount': discount,
                    'taxes_and_fees': taxes['total'],
                    'total_amount': total_amount,
                    'special_requests': request.special_requests,
                    'promo_code': request.promo_code
                }
            )
    except RoomNotAvailableError:
        raise HTTPException(409, "Room not available for selected dates")
    except LockNotAcquiredError:
        raise HTTPException(503, "System busy, please retry")
    
    # Send confirmation email in background
    background_tasks.add_task(
        send_confirmation_email,
        booking.id,
        request.guest_details.email
    )
    
    # Update search index
    background_tasks.add_task(
        update_availability_index,
        request.hotel_id
    )
    
    hotel = await get_hotel(db, request.hotel_id)
    room_type = await get_room_type(db, request.room_type_id)
    
    return BookingResponse(
        booking_id=str(booking.id),
        confirmation_code=booking.confirmation_code,
        status=booking.status,
        hotel_name=hotel.name,
        room_type=room_type.name,
        check_in=booking.check_in,
        check_out=booking.check_out,
        total_amount=booking.total_amount,
        currency="USD"
    )


@app.get("/api/v1/bookings/{booking_id}")
async def get_booking(
    booking_id: str,
    db: AsyncSession = Depends(get_db)
):
    """Get booking details."""
    booking = await db.get(Reservation, booking_id)
    
    if not booking:
        raise HTTPException(404, "Booking not found")
    
    return booking


@app.post("/api/v1/bookings/{booking_id}/cancel")
async def cancel_booking(
    booking_id: str,
    reason: str = "",
    db: AsyncSession = Depends(get_db)
):
    """Cancel a booking."""
    booking = await db.get(Reservation, booking_id)
    
    if not booking:
        raise HTTPException(404, "Booking not found")
    
    state_machine = ReservationStateMachine(booking)
    
    if not state_machine.can_transition(ReservationStatus.CANCELLED):
        raise HTTPException(400, "Booking cannot be cancelled")
    
    # Calculate refund
    refund_amount = calculate_refund(booking, datetime.utcnow())
    
    await state_machine.transition(
        ReservationStatus.CANCELLED,
        db,
        reason=reason
    )
    
    booking.refund_amount = refund_amount
    await db.commit()
    
    return {
        "booking_id": booking_id,
        "status": "cancelled",
        "refund_amount": refund_amount
    }
```

---

## Search Service

### Elasticsearch Search Implementation

```python
from elasticsearch import AsyncElasticsearch
from typing import List, Optional, Dict, Any
from dataclasses import dataclass
from datetime import date


@dataclass
class SearchParams:
    city: Optional[str] = None
    lat: Optional[float] = None
    lng: Optional[float] = None
    radius_km: float = 10.0
    check_in: date = None
    check_out: date = None
    guests: int = 2
    rooms: int = 1
    min_price: Optional[float] = None
    max_price: Optional[float] = None
    amenities: Optional[List[str]] = None
    star_rating: Optional[List[int]] = None
    sort_by: str = "popularity"
    page: int = 1
    limit: int = 20


class HotelSearchService:
    """
    Hotel search service using Elasticsearch.
    """
    
    def __init__(
        self,
        es_client: AsyncElasticsearch,
        inventory_service: InventoryService,
        ranker: HotelRanker
    ):
        self.es = es_client
        self.inventory = inventory_service
        self.ranker = ranker
        self.index = "hotels"
    
    async def search(
        self,
        params: SearchParams,
        user: Optional[dict] = None
    ) -> Dict[str, Any]:
        """Execute hotel search."""
        
        # Build Elasticsearch query
        query = self._build_query(params)
        
        # Execute search (fetch extra for availability filtering)
        fetch_size = params.limit * 3
        
        result = await self.es.search(
            index=self.index,
            body={
                "query": query,
                "size": fetch_size,
                "from": 0,
                "_source": True
            }
        )
        
        hits = result['hits']['hits']
        
        # Check availability
        hotel_ids = [hit['_id'] for hit in hits]
        availability = await self.inventory.check_availability_batch(
            hotel_ids,
            params.check_in,
            params.check_out,
            params.rooms
        )
        
        # Filter to available hotels
        available_hits = [
            hit for hit in hits
            if availability.get(hit['_id'], {}).get('available', False)
        ]
        
        # Rank results
        for hit in available_hits:
            hit['_source']['_score'] = hit['_score']
            hit['_source']['lowest_price'] = availability[hit['_id']].get('lowest_price')
            hit['_source']['available_rooms'] = availability[hit['_id']].get('rooms_left')
            
            # Calculate ranking score
            hit['ranking_score'] = self.ranker.calculate_score(
                hit['_source'],
                params.__dict__,
                user
            )
        
        # Sort by ranking score
        if params.sort_by == "popularity":
            available_hits.sort(key=lambda x: x['ranking_score'], reverse=True)
        elif params.sort_by == "price":
            available_hits.sort(key=lambda x: x['_source'].get('lowest_price', float('inf')))
        elif params.sort_by == "rating":
            available_hits.sort(key=lambda x: x['_source'].get('rating_score', 0), reverse=True)
        
        # Paginate
        start = (params.page - 1) * params.limit
        paginated = available_hits[start:start + params.limit]
        
        # Build response
        hotels = [self._format_hotel(hit, params) for hit in paginated]
        
        return {
            "hotels": hotels,
            "total": len(available_hits),
            "page": params.page,
            "limit": params.limit,
            "has_more": len(available_hits) > start + params.limit
        }
    
    def _build_query(self, params: SearchParams) -> dict:
        """Build Elasticsearch query."""
        must = []
        filter_clauses = [{"term": {"status": "active"}}]
        
        # Location query
        if params.lat and params.lng:
            filter_clauses.append({
                "geo_distance": {
                    "distance": f"{params.radius_km}km",
                    "location": {
                        "lat": params.lat,
                        "lon": params.lng
                    }
                }
            })
        elif params.city:
            must.append({
                "match": {
                    "city": {
                        "query": params.city,
                        "fuzziness": "AUTO"
                    }
                }
            })
        
        # Star rating filter
        if params.star_rating:
            filter_clauses.append({
                "terms": {"star_rating": params.star_rating}
            })
        
        # Price range filter
        if params.min_price or params.max_price:
            price_range = {}
            if params.min_price:
                price_range["gte"] = params.min_price
            if params.max_price:
                price_range["lte"] = params.max_price
            filter_clauses.append({
                "range": {"price_range.min": price_range}
            })
        
        # Amenities filter
        if params.amenities:
            for amenity in params.amenities:
                filter_clauses.append({
                    "term": {"amenities": amenity}
                })
        
        return {
            "bool": {
                "must": must if must else [{"match_all": {}}],
                "filter": filter_clauses
            }
        }
    
    def _format_hotel(self, hit: dict, params: SearchParams) -> dict:
        """Format hotel for response."""
        source = hit['_source']
        
        return {
            "id": hit['_id'],
            "name": source['name'],
            "star_rating": source.get('star_rating'),
            "city": source.get('city'),
            "location": source.get('location'),
            "rating": {
                "score": source.get('rating_score'),
                "count": source.get('rating_count')
            },
            "pricing": {
                "lowest_price": source.get('lowest_price'),
                "currency": "USD"
            },
            "availability": {
                "rooms_left": source.get('available_rooms'),
                "urgency": source.get('available_rooms', 10) <= 3
            },
            "amenities": source.get('amenities', [])[:5],
            "image_url": source.get('main_image_url')
        }
```

---

## Inventory Service

### Inventory Management

```python
from sqlalchemy.ext.asyncio import AsyncSession
from sqlalchemy import select, update
from datetime import date, timedelta
from typing import Dict, List
import redis.asyncio as redis


class InventoryService:
    """
    Manages room inventory and availability.
    """
    
    def __init__(
        self,
        db_session_factory,
        redis_client: redis.Redis
    ):
        self.db_factory = db_session_factory
        self.redis = redis_client
        self.cache_ttl = 300  # 5 minutes
    
    async def check_availability(
        self,
        room_type_id: str,
        check_in: date,
        check_out: date,
        rooms_needed: int = 1
    ) -> dict:
        """Check if rooms are available for date range."""
        
        # Try cache first
        cache_key = f"avail:{room_type_id}:{check_in}:{check_out}"
        cached = await self.redis.get(cache_key)
        
        if cached:
            return json.loads(cached)
        
        # Query database
        async with self.db_factory() as db:
            result = await db.execute(
                select(RoomInventory)
                .where(
                    RoomInventory.room_type_id == room_type_id,
                    RoomInventory.date >= check_in,
                    RoomInventory.date < check_out,
                    RoomInventory.status == 'open'
                )
            )
            inventory = result.scalars().all()
        
        # Check all dates have availability
        dates_needed = (check_out - check_in).days
        
        if len(inventory) < dates_needed:
            return {"available": False, "reason": "dates_not_open"}
        
        min_available = min(inv.available_rooms for inv in inventory)
        
        if min_available < rooms_needed:
            return {
                "available": False,
                "reason": "insufficient_rooms",
                "rooms_available": min_available
            }
        
        # Get lowest rate
        lowest_rate = min(
            await self._get_rate(room_type_id, inv.date)
            for inv in inventory
        )
        
        response = {
            "available": True,
            "rooms_left": min_available,
            "lowest_price": lowest_rate
        }
        
        # Cache result
        await self.redis.setex(
            cache_key,
            self.cache_ttl,
            json.dumps(response)
        )
        
        return response
    
    async def check_availability_batch(
        self,
        hotel_ids: List[str],
        check_in: date,
        check_out: date,
        rooms_needed: int = 1
    ) -> Dict[str, dict]:
        """Check availability for multiple hotels."""
        
        # Get room types for hotels
        async with self.db_factory() as db:
            result = await db.execute(
                select(RoomType)
                .where(RoomType.hotel_id.in_(hotel_ids))
            )
            room_types = result.scalars().all()
        
        # Check availability for each
        availability = {}
        
        tasks = []
        for rt in room_types:
            tasks.append(
                self.check_availability(
                    rt.id, check_in, check_out, rooms_needed
                )
            )
        
        results = await asyncio.gather(*tasks)
        
        # Aggregate by hotel (best room type)
        hotel_room_types = {}
        for rt, avail in zip(room_types, results):
            if rt.hotel_id not in hotel_room_types:
                hotel_room_types[rt.hotel_id] = []
            hotel_room_types[rt.hotel_id].append((rt, avail))
        
        for hotel_id, room_avails in hotel_room_types.items():
            available_rooms = [
                (rt, a) for rt, a in room_avails
                if a.get('available', False)
            ]
            
            if available_rooms:
                # Find cheapest available
                cheapest = min(
                    available_rooms,
                    key=lambda x: x[1].get('lowest_price', float('inf'))
                )
                availability[hotel_id] = {
                    "available": True,
                    "rooms_left": cheapest[1]['rooms_left'],
                    "lowest_price": cheapest[1]['lowest_price']
                }
            else:
                availability[hotel_id] = {"available": False}
        
        return availability
    
    async def reserve_inventory(
        self,
        room_type_id: str,
        check_in: date,
        check_out: date,
        rooms: int,
        db: AsyncSession
    ) -> bool:
        """
        Reserve inventory for a booking.
        Must be called within a transaction with FOR UPDATE lock.
        """
        
        current = check_in
        while current < check_out:
            result = await db.execute(
                update(RoomInventory)
                .where(
                    RoomInventory.room_type_id == room_type_id,
                    RoomInventory.date == current,
                    RoomInventory.available_rooms >= rooms
                )
                .values(
                    booked_rooms=RoomInventory.booked_rooms + rooms,
                    version=RoomInventory.version + 1
                )
            )
            
            if result.rowcount == 0:
                return False
            
            current += timedelta(days=1)
        
        # Invalidate cache
        await self._invalidate_cache(room_type_id, check_in, check_out)
        
        return True
    
    async def release_inventory(
        self,
        room_type_id: str,
        check_in: date,
        check_out: date,
        rooms: int,
        db: AsyncSession
    ):
        """Release inventory on cancellation."""
        
        await db.execute(
            update(RoomInventory)
            .where(
                RoomInventory.room_type_id == room_type_id,
                RoomInventory.date >= check_in,
                RoomInventory.date < check_out
            )
            .values(
                booked_rooms=RoomInventory.booked_rooms - rooms
            )
        )
        
        await self._invalidate_cache(room_type_id, check_in, check_out)
    
    async def _invalidate_cache(
        self,
        room_type_id: str,
        check_in: date,
        check_out: date
    ):
        """Invalidate availability cache."""
        pattern = f"avail:{room_type_id}:*"
        keys = await self.redis.keys(pattern)
        if keys:
            await self.redis.delete(*keys)
    
    async def _get_rate(self, room_type_id: str, d: date) -> float:
        """Get rate for room type and date."""
        cache_key = f"rate:{room_type_id}:{d}"
        cached = await self.redis.get(cache_key)
        
        if cached:
            return float(cached)
        
        async with self.db_factory() as db:
            result = await db.execute(
                select(RoomRate.base_price)
                .where(
                    RoomRate.room_type_id == room_type_id,
                    RoomRate.date == d
                )
                .limit(1)
            )
            rate = result.scalar()
        
        if rate:
            await self.redis.setex(cache_key, 900, str(rate))
            return float(rate)
        
        return 0.0
```

---

## Database Models (SQLAlchemy)

```python
from sqlalchemy import (
    Column, String, Integer, Date, DateTime, Numeric,
    ForeignKey, Boolean, Text, Index, CheckConstraint
)
from sqlalchemy.dialects.postgresql import UUID, JSONB
from sqlalchemy.orm import relationship, declarative_base
from sqlalchemy.sql import func
from geoalchemy2 import Geography
import uuid

Base = declarative_base()


class Hotel(Base):
    __tablename__ = 'hotels'
    
    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    name = Column(String(255), nullable=False)
    slug = Column(String(255), unique=True, nullable=False)
    description = Column(Text)
    star_rating = Column(Integer)
    
    street_address = Column(String(255))
    city = Column(String(100), nullable=False)
    state = Column(String(100))
    country = Column(String(2), nullable=False)
    postal_code = Column(String(20))
    
    location = Column(Geography('POINT', srid=4326), nullable=False)
    
    phone = Column(String(20))
    email = Column(String(255))
    
    check_in_time = Column(String(5), default='15:00')
    check_out_time = Column(String(5), default='11:00')
    policies = Column(JSONB, default={})
    
    status = Column(String(20), default='active')
    created_at = Column(DateTime(timezone=True), server_default=func.now())
    updated_at = Column(DateTime(timezone=True), onupdate=func.now())
    
    room_types = relationship("RoomType", back_populates="hotel")
    
    __table_args__ = (
        Index('idx_hotels_city', 'city'),
        Index('idx_hotels_status', 'status'),
    )


class RoomType(Base):
    __tablename__ = 'room_types'
    
    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    hotel_id = Column(UUID(as_uuid=True), ForeignKey('hotels.id'), nullable=False)
    
    name = Column(String(100), nullable=False)
    description = Column(Text)
    max_occupancy = Column(Integer, default=2)
    bed_type = Column(String(50))
    size_sqm = Column(Integer)
    amenities = Column(JSONB, default=[])
    total_rooms = Column(Integer, default=1)
    status = Column(String(20), default='active')
    
    created_at = Column(DateTime(timezone=True), server_default=func.now())
    
    hotel = relationship("Hotel", back_populates="room_types")
    inventory = relationship("RoomInventory", back_populates="room_type")


class RoomInventory(Base):
    __tablename__ = 'room_inventory'
    
    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    room_type_id = Column(UUID(as_uuid=True), ForeignKey('room_types.id'), nullable=False)
    date = Column(Date, nullable=False)
    
    total_rooms = Column(Integer, nullable=False)
    booked_rooms = Column(Integer, default=0)
    blocked_rooms = Column(Integer, default=0)
    
    status = Column(String(20), default='open')
    min_stay = Column(Integer, default=1)
    
    version = Column(Integer, default=1)
    updated_at = Column(DateTime(timezone=True), onupdate=func.now())
    
    room_type = relationship("RoomType", back_populates="inventory")
    
    __table_args__ = (
        Index('idx_inventory_room_date', 'room_type_id', 'date', unique=True),
        CheckConstraint('total_rooms - booked_rooms - blocked_rooms >= 0', name='positive_availability'),
    )


class Reservation(Base):
    __tablename__ = 'reservations'
    
    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    confirmation_code = Column(String(20), unique=True, nullable=False)
    
    user_id = Column(UUID(as_uuid=True), ForeignKey('users.id'))
    hotel_id = Column(UUID(as_uuid=True), ForeignKey('hotels.id'), nullable=False)
    room_type_id = Column(UUID(as_uuid=True), ForeignKey('room_types.id'), nullable=False)
    
    check_in = Column(Date, nullable=False)
    check_out = Column(Date, nullable=False)
    rooms_booked = Column(Integer, default=1)
    adults = Column(Integer, default=2)
    children = Column(Integer, default=0)
    
    room_rate = Column(Numeric(10, 2), nullable=False)
    discount_amount = Column(Numeric(10, 2), default=0)
    taxes_and_fees = Column(Numeric(10, 2), default=0)
    total_amount = Column(Numeric(10, 2), nullable=False)
    
    status = Column(String(20), default='pending')
    
    guest_first_name = Column(String(100), nullable=False)
    guest_last_name = Column(String(100), nullable=False)
    guest_email = Column(String(255), nullable=False)
    guest_phone = Column(String(20))
    
    special_requests = Column(Text)
    cancelled_at = Column(DateTime(timezone=True))
    cancellation_reason = Column(Text)
    refund_amount = Column(Numeric(10, 2))
    
    created_at = Column(DateTime(timezone=True), server_default=func.now())
    updated_at = Column(DateTime(timezone=True), onupdate=func.now())
    
    __table_args__ = (
        Index('idx_reservations_hotel', 'hotel_id'),
        Index('idx_reservations_dates', 'hotel_id', 'check_in', 'check_out'),
        Index('idx_reservations_status', 'status'),
    )
```

---

## Next Steps

Continue to **[05_architecture_deep_dive.md](./05_architecture_deep_dive.md)** for detailed architecture.
