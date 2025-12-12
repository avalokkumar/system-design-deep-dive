# Pricing Algorithms - Hotel Reservation System

## Overview

This document covers dynamic pricing, rate management, promotions, and revenue optimization strategies.

---

## Pricing Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Pricing Inputs"
        BASE[Base Rate]
        SEASON[Seasonality]
        DEMAND[Demand Forecast]
        COMP[Competitor Rates]
        INV[Inventory Level]
    end
    
    subgraph "Pricing Engine"
        RULES[Rule Engine]
        ML[ML Model]
        OPT[Revenue Optimizer]
    end
    
    subgraph "Output"
        RATE[Final Rate]
        MINMAX[Min/Max Bounds]
        REC[Recommendations]
    end
    
    BASE --> RULES
    SEASON --> RULES
    DEMAND --> ML
    COMP --> ML
    INV --> RULES
    RULES --> OPT
    ML --> OPT
    OPT --> RATE
    OPT --> MINMAX
    OPT --> REC
    
    style OPT fill:#10b981,stroke:#34d399,color:#ffffff
    style ML fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
```

---

## Pricing Factors

### Factor Breakdown

| Factor | Weight | Description |
|--------|--------|-------------|
| **Base Rate** | Foundation | Room type base price |
| **Seasonality** | 20-50% | High/low season adjustments |
| **Day of Week** | 10-30% | Weekend premium |
| **Occupancy** | 10-40% | Dynamic based on demand |
| **Lead Time** | 5-20% | Booking window pricing |
| **Length of Stay** | 5-15% | LOS discounts |
| **Competitor** | 10-20% | Market positioning |

---

## Dynamic Pricing Engine

### Rule-Based Pricing

```python
from dataclasses import dataclass
from datetime import date, timedelta
from decimal import Decimal
from typing import List, Optional


@dataclass
class PricingContext:
    room_type_id: str
    hotel_id: str
    date: date
    base_rate: Decimal
    occupancy_percent: float
    lead_days: int
    day_of_week: int  # 0=Monday, 6=Sunday
    is_holiday: bool
    competitor_avg_rate: Optional[Decimal]
    length_of_stay: int


@dataclass  
class PriceAdjustment:
    name: str
    multiplier: Decimal
    reason: str


class RuleBasedPricingEngine:
    """
    Rule-based dynamic pricing engine.
    Applies adjustments based on various factors.
    """
    
    def calculate_rate(self, ctx: PricingContext) -> Decimal:
        """Calculate final rate with all adjustments."""
        adjustments = []
        
        # Seasonality
        adjustments.append(self._seasonal_adjustment(ctx))
        
        # Day of week
        adjustments.append(self._day_of_week_adjustment(ctx))
        
        # Occupancy-based
        adjustments.append(self._occupancy_adjustment(ctx))
        
        # Lead time
        adjustments.append(self._lead_time_adjustment(ctx))
        
        # Length of stay
        adjustments.append(self._los_adjustment(ctx))
        
        # Holiday
        if ctx.is_holiday:
            adjustments.append(self._holiday_adjustment(ctx))
        
        # Apply all adjustments
        final_rate = ctx.base_rate
        for adj in adjustments:
            final_rate *= adj.multiplier
        
        # Apply min/max bounds
        final_rate = self._apply_bounds(final_rate, ctx)
        
        return final_rate.quantize(Decimal('0.01'))
    
    def _seasonal_adjustment(self, ctx: PricingContext) -> PriceAdjustment:
        """Adjust based on season."""
        month = ctx.date.month
        
        # High season: June-August, December
        if month in [6, 7, 8, 12]:
            return PriceAdjustment("high_season", Decimal("1.30"), "Peak season")
        # Shoulder season: April-May, September-October
        elif month in [4, 5, 9, 10]:
            return PriceAdjustment("shoulder_season", Decimal("1.10"), "Shoulder season")
        # Low season
        else:
            return PriceAdjustment("low_season", Decimal("0.90"), "Low season")
    
    def _day_of_week_adjustment(self, ctx: PricingContext) -> PriceAdjustment:
        """Weekend premium."""
        # Friday and Saturday
        if ctx.day_of_week in [4, 5]:
            return PriceAdjustment("weekend", Decimal("1.20"), "Weekend rate")
        # Sunday
        elif ctx.day_of_week == 6:
            return PriceAdjustment("sunday", Decimal("1.05"), "Sunday rate")
        else:
            return PriceAdjustment("weekday", Decimal("1.00"), "Weekday rate")
    
    def _occupancy_adjustment(self, ctx: PricingContext) -> PriceAdjustment:
        """Dynamic pricing based on occupancy."""
        occ = ctx.occupancy_percent
        
        if occ >= 90:
            return PriceAdjustment("high_demand", Decimal("1.40"), "Very high demand")
        elif occ >= 80:
            return PriceAdjustment("high_demand", Decimal("1.25"), "High demand")
        elif occ >= 70:
            return PriceAdjustment("moderate_demand", Decimal("1.10"), "Moderate demand")
        elif occ >= 50:
            return PriceAdjustment("normal", Decimal("1.00"), "Normal demand")
        elif occ >= 30:
            return PriceAdjustment("low_demand", Decimal("0.90"), "Low demand")
        else:
            return PriceAdjustment("very_low", Decimal("0.80"), "Very low demand")
    
    def _lead_time_adjustment(self, ctx: PricingContext) -> PriceAdjustment:
        """Adjust based on booking lead time."""
        lead = ctx.lead_days
        
        if lead <= 1:  # Last minute
            return PriceAdjustment("last_minute", Decimal("1.15"), "Last minute booking")
        elif lead <= 7:
            return PriceAdjustment("short_lead", Decimal("1.05"), "Short lead time")
        elif lead >= 60:  # Early booking
            return PriceAdjustment("early_bird", Decimal("0.95"), "Early booking discount")
        else:
            return PriceAdjustment("normal_lead", Decimal("1.00"), "Normal lead time")
    
    def _los_adjustment(self, ctx: PricingContext) -> PriceAdjustment:
        """Length of stay discounts."""
        los = ctx.length_of_stay
        
        if los >= 7:
            return PriceAdjustment("weekly", Decimal("0.85"), "Weekly stay discount")
        elif los >= 4:
            return PriceAdjustment("extended", Decimal("0.92"), "Extended stay discount")
        elif los >= 2:
            return PriceAdjustment("multi_night", Decimal("0.97"), "Multi-night discount")
        else:
            return PriceAdjustment("single", Decimal("1.00"), "Single night")
    
    def _holiday_adjustment(self, ctx: PricingContext) -> PriceAdjustment:
        """Holiday premium."""
        return PriceAdjustment("holiday", Decimal("1.25"), "Holiday rate")
    
    def _apply_bounds(self, rate: Decimal, ctx: PricingContext) -> Decimal:
        """Apply min/max rate bounds."""
        min_rate = ctx.base_rate * Decimal("0.50")
        max_rate = ctx.base_rate * Decimal("3.00")
        
        return max(min_rate, min(rate, max_rate))
```

---

## ML-Based Pricing

### Demand Forecasting

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph LR
    subgraph "Features"
        HIST[Historical Bookings]
        EVENT[Local Events]
        WEATHER[Weather]
        SEARCHVOL[Search Volume]
    end
    
    subgraph "Model"
        LSTM[LSTM/Prophet]
    end
    
    subgraph "Output"
        DEMANDOUT[Demand Forecast]
        PRICE[Recommended Price]
    end
    
    HIST --> LSTM
    EVENT --> LSTM
    WEATHER --> LSTM
    SEARCHVOL --> LSTM
    LSTM --> DEMANDOUT
    DEMANDOUT --> PRICE
    
    style LSTM fill:#8b5cf6,stroke:#a78bfa,color:#ffffff
```

### Price Optimization Model

```python
import numpy as np
from sklearn.ensemble import GradientBoostingRegressor
from typing import Tuple


class MLPricingModel:
    """
    Machine learning model for price optimization.
    Predicts demand at different price points.
    """
    
    def __init__(self):
        self.demand_model = GradientBoostingRegressor(
            n_estimators=100,
            max_depth=5,
            learning_rate=0.1
        )
        self.is_trained = False
    
    def train(self, X: np.ndarray, y: np.ndarray):
        """Train demand prediction model."""
        self.demand_model.fit(X, y)
        self.is_trained = True
    
    def predict_demand(self, features: np.ndarray) -> float:
        """Predict booking probability at given price."""
        if not self.is_trained:
            raise ValueError("Model not trained")
        return self.demand_model.predict(features.reshape(1, -1))[0]
    
    def optimize_price(
        self,
        base_features: np.ndarray,
        price_range: Tuple[float, float],
        room_cost: float
    ) -> Tuple[float, float]:
        """
        Find optimal price that maximizes expected revenue.
        
        Returns:
            optimal_price: Price that maximizes revenue
            expected_revenue: Expected revenue at optimal price
        """
        min_price, max_price = price_range
        prices = np.linspace(min_price, max_price, 50)
        
        best_price = min_price
        best_revenue = 0
        
        for price in prices:
            # Create feature vector with this price
            features = np.append(base_features, price)
            
            # Predict demand (booking probability)
            demand = self.predict_demand(features)
            
            # Expected revenue = price * demand - cost * demand
            expected_revenue = (price - room_cost) * demand
            
            if expected_revenue > best_revenue:
                best_revenue = expected_revenue
                best_price = price
        
        return best_price, best_revenue


def prepare_features(ctx: PricingContext) -> np.ndarray:
    """Prepare feature vector for ML model."""
    return np.array([
        ctx.occupancy_percent,
        ctx.lead_days,
        ctx.day_of_week,
        1 if ctx.is_holiday else 0,
        ctx.date.month,
        float(ctx.competitor_avg_rate or 0),
        ctx.length_of_stay
    ])
```

---

## Rate Plans

### Rate Plan Types

| Plan | Description | Typical Discount |
|------|-------------|------------------|
| **BAR** | Best Available Rate | Base rate |
| **Advance Purchase** | Non-refundable, early booking | 15-25% off |
| **Member Rate** | Loyalty program | 10-15% off |
| **Package** | Room + breakfast/parking | Value-add |
| **Corporate** | Business rates | 10-20% off |
| **Promotional** | Limited time offers | Variable |

### Rate Calculation

```python
@dataclass
class RatePlan:
    id: str
    code: str
    name: str
    discount_percent: Decimal
    is_refundable: bool
    requires_prepayment: bool
    min_advance_days: int
    max_advance_days: Optional[int]
    member_only: bool
    meal_plan: str  # 'room_only', 'breakfast', 'half_board'
    

class RateCalculator:
    """Calculate rates for different rate plans."""
    
    def __init__(self, pricing_engine: RuleBasedPricingEngine):
        self.pricing_engine = pricing_engine
    
    def calculate_all_rates(
        self,
        ctx: PricingContext,
        rate_plans: List[RatePlan]
    ) -> List[dict]:
        """Calculate rates for all applicable rate plans."""
        
        # Get base dynamic rate
        base_rate = self.pricing_engine.calculate_rate(ctx)
        
        rates = []
        for plan in rate_plans:
            if not self._is_plan_applicable(plan, ctx):
                continue
            
            plan_rate = self._calculate_plan_rate(base_rate, plan)
            
            rates.append({
                'rate_plan_id': plan.id,
                'rate_plan_code': plan.code,
                'rate_plan_name': plan.name,
                'price_per_night': plan_rate,
                'total_price': plan_rate * ctx.length_of_stay,
                'is_refundable': plan.is_refundable,
                'meal_plan': plan.meal_plan
            })
        
        # Sort by price
        rates.sort(key=lambda x: x['price_per_night'])
        
        return rates
    
    def _is_plan_applicable(self, plan: RatePlan, ctx: PricingContext) -> bool:
        """Check if rate plan is applicable for this booking."""
        
        # Check advance purchase requirements
        if plan.min_advance_days and ctx.lead_days < plan.min_advance_days:
            return False
        
        if plan.max_advance_days and ctx.lead_days > plan.max_advance_days:
            return False
        
        return True
    
    def _calculate_plan_rate(
        self,
        base_rate: Decimal,
        plan: RatePlan
    ) -> Decimal:
        """Apply rate plan discount."""
        discount = plan.discount_percent / 100
        return base_rate * (1 - discount)
```

---

## Promotions & Discounts

### Promotion Types

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4f46e5', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#6366f1', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0f172a', 'background': '#0f172a', 'mainBkg': '#1e293b', 'nodeBorder': '#6366f1', 'clusterBkg': '#1e293b', 'titleColor': '#e2e8f0', 'edgeLabelBackground': '#1e293b'}}}%%
graph TB
    subgraph "Promotion Types"
        PCT[Percentage Off]
        FIXED[Fixed Amount Off]
        FREE[Free Night]
        UPGRADE[Room Upgrade]
        BUNDLE[Package Deal]
    end
    
    subgraph "Conditions"
        DATE[Date Range]
        LOS[Min Stay]
        BOOK[Booking Window]
        USERTYPE[User Type]
        CODE[Promo Code]
    end
    
    PCT --> DATE
    PCT --> LOS
    FIXED --> BOOK
    FREE --> USERTYPE
    BUNDLE --> CODE
    UPGRADE --> DATE
    
    style PCT fill:#10b981,stroke:#34d399,color:#ffffff
```

### Promotion Engine

```python
@dataclass
class Promotion:
    id: str
    code: str
    name: str
    discount_type: str  # 'percent', 'fixed', 'free_night'
    discount_value: Decimal
    start_date: date
    end_date: date
    min_nights: int
    max_uses: Optional[int]
    current_uses: int
    applicable_hotels: Optional[List[str]]
    applicable_room_types: Optional[List[str]]
    

class PromotionEngine:
    """Apply and validate promotions."""
    
    def validate_promotion(
        self,
        promo: Promotion,
        booking_data: dict
    ) -> Tuple[bool, Optional[str]]:
        """Validate if promotion can be applied."""
        
        today = date.today()
        
        # Check date validity
        if not (promo.start_date <= today <= promo.end_date):
            return False, "Promotion not active"
        
        # Check usage limit
        if promo.max_uses and promo.current_uses >= promo.max_uses:
            return False, "Promotion usage limit reached"
        
        # Check minimum nights
        nights = (booking_data['check_out'] - booking_data['check_in']).days
        if nights < promo.min_nights:
            return False, f"Minimum {promo.min_nights} nights required"
        
        # Check hotel/room type restrictions
        if promo.applicable_hotels:
            if booking_data['hotel_id'] not in promo.applicable_hotels:
                return False, "Promotion not valid for this hotel"
        
        return True, None
    
    def apply_promotion(
        self,
        promo: Promotion,
        subtotal: Decimal,
        nights: int
    ) -> Decimal:
        """Calculate discount amount."""
        
        if promo.discount_type == 'percent':
            return subtotal * (promo.discount_value / 100)
        
        elif promo.discount_type == 'fixed':
            return min(promo.discount_value, subtotal)
        
        elif promo.discount_type == 'free_night':
            # Free night = subtract average nightly rate
            avg_rate = subtotal / nights
            free_nights = int(promo.discount_value)
            return min(avg_rate * free_nights, subtotal)
        
        return Decimal('0')
```

---

## Revenue Management

### Key Metrics

| Metric | Formula | Target |
|--------|---------|--------|
| **ADR** | Revenue / Rooms Sold | Maximize |
| **Occupancy** | Rooms Sold / Available | Balance |
| **RevPAR** | ADR × Occupancy | Optimize |
| **GOPPAR** | GOP / Available Rooms | Ultimate |

### RevPAR Optimization

```python
def optimize_revpar(
    available_rooms: int,
    demand_curve: callable,  # demand = f(price)
    price_range: Tuple[float, float],
    variable_cost: float
) -> dict:
    """
    Find price that maximizes RevPAR.
    
    RevPAR = ADR × Occupancy
           = Price × (Rooms Sold / Available Rooms)
    """
    min_price, max_price = price_range
    prices = np.linspace(min_price, max_price, 100)
    
    best_price = min_price
    best_revpar = 0
    best_metrics = {}
    
    for price in prices:
        # Predict demand at this price
        expected_demand = demand_curve(price)
        rooms_sold = min(expected_demand, available_rooms)
        
        # Calculate metrics
        occupancy = rooms_sold / available_rooms
        revenue = price * rooms_sold
        adr = price
        revpar = adr * occupancy
        
        # GOP calculation
        gop = (price - variable_cost) * rooms_sold
        goppar = gop / available_rooms
        
        if revpar > best_revpar:
            best_revpar = revpar
            best_price = price
            best_metrics = {
                'price': price,
                'expected_rooms_sold': rooms_sold,
                'occupancy': occupancy,
                'adr': adr,
                'revpar': revpar,
                'goppar': goppar
            }
    
    return best_metrics
```

---

## Taxes and Fees

```python
@dataclass
class TaxConfig:
    name: str
    rate: Decimal
    type: str  # 'percentage', 'per_night', 'per_stay'
    taxable_base: str  # 'room_rate', 'total'
    

class TaxCalculator:
    """Calculate taxes and fees."""
    
    def __init__(self, taxes: List[TaxConfig]):
        self.taxes = taxes
    
    def calculate(
        self,
        room_rate: Decimal,
        nights: int,
        rooms: int
    ) -> dict:
        """Calculate all taxes and fees."""
        
        tax_breakdown = []
        total_taxes = Decimal('0')
        
        for tax in self.taxes:
            if tax.type == 'percentage':
                amount = room_rate * nights * rooms * (tax.rate / 100)
            elif tax.type == 'per_night':
                amount = tax.rate * nights * rooms
            elif tax.type == 'per_stay':
                amount = tax.rate * rooms
            
            tax_breakdown.append({
                'name': tax.name,
                'amount': amount.quantize(Decimal('0.01'))
            })
            total_taxes += amount
        
        return {
            'breakdown': tax_breakdown,
            'total': total_taxes.quantize(Decimal('0.01'))
        }


# Example usage
DEFAULT_TAXES = [
    TaxConfig("City Tax", Decimal("10"), "percentage", "room_rate"),
    TaxConfig("Tourism Fee", Decimal("3.50"), "per_night", "room_rate"),
    TaxConfig("Resort Fee", Decimal("25"), "per_stay", "room_rate"),
]
```

---

## Next Steps

Continue to **[04_code_examples.md](./04_code_examples.md)** for implementation examples.
