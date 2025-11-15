# Dynamic Train Class & Pricing Implementation

## Overview
This document describes the implementation of dynamic train class display with schedule-specific pricing and capacities in the booking form.

## Problem Statement
Previously, the booking form (`http://localhost:8080/bookings/new/{scheduleId}`) displayed hardcoded train classes (First, Second, Third) with fixed prices (1500, 1000, 500). This didn't reflect:
- The actual train classes configured for each train
- The specific pricing set by admin for each schedule
- The capacity of each class

## Solution Implemented

### 1. Backend Changes - BookingController.java

**File**: `RailLinkWB/RailLink/demo/src/main/java/com/raillink/controller/BookingController.java`

**Method Updated**: `newBooking()` (lines 134-188)

**What was added**:
```java
// Get train classes and capacities from the train
Map<String, Integer> trainClasses = schedule.getTrain().getClasses();

// Get schedule-specific pricing
Map<String, BigDecimal> schedulePricing = schedule.getPricing();

// Build combined class information with pricing and capacity
Map<String, Map<String, Object>> classInfo = new LinkedHashMap<>();
// For each train class, combine capacity and price information
// Price comes from schedule if available, otherwise uses defaults
```

**Key Features**:
- Retrieves train classes and their capacities from the Train model
- Retrieves schedule-specific pricing from the Schedule model
- Combines this information into a `classInfo` map
- Falls back to default pricing if schedule pricing not set
- Passes `classInfo` to the view for dynamic rendering

### 2. Frontend Changes - booking-form.html

**File**: `RailLinkWB/RailLink/demo/src/main/resources/templates/booking-form.html`

**Changes Made**:

#### A. Dynamic Class Rendering (lines 256-288)
Replaced hardcoded HTML with Thymeleaf template that:
- Shows error message if no classes are available
- Dynamically generates class cards for each available class
- Displays actual price from schedule
- Shows capacity for each class
- Uses data attributes for JavaScript interaction

```html
<div th:each="entry, iterStat : ${classInfo}" class="class-option" 
     th:data-class="${entry.key}" 
     th:data-price="${entry.value.price}" 
     th:data-capacity="${entry.value.capacity}">
    <!-- Class card with dynamic data -->
</div>
```

#### B. JavaScript Updates (lines 353-425)
- Updated to read price from `data-price` attribute (supports decimals)
- Improved price formatting with proper decimal places
- Added null-safe operators for better error handling

## How It Works - Complete Flow

### Admin Side (Schedule Creation):
1. Admin goes to `/admin/schedules/add`
2. Selects a train
3. System loads train classes automatically
4. Admin sets price for each class (e.g., First Class: 2000, Second Class: 1200)
5. Admin saves schedule with pricing

### User Side (Booking):
1. User searches for trains and clicks "Book" on a schedule
2. System loads schedule data
3. `BookingController.newBooking()` extracts:
   - Train classes from `schedule.getTrain().getClasses()`
   - Schedule pricing from `schedule.getPricing()`
   - Combines them into `classInfo` map
4. Booking form renders only available classes with actual prices
5. User sees:
   - Class name (e.g., "First Class")
   - Price set by admin (e.g., "Rs. 2000.00")
   - Capacity (e.g., "50 seats")
6. User selects class and quantity
7. Total price calculated: `quantity × class_price`

## Data Flow Diagram

```
Train Model
└── classesJson: {"First Class": 50, "Second Class": 100}
    ↓
Schedule Model  
└── pricingJson: {"First Class": 2000.00, "Second Class": 1200.00}
    ↓
BookingController
└── Combines train classes + schedule pricing
    ↓
classInfo Map
└── {
      "First Class": {capacity: 50, price: 2000.00},
      "Second Class": {capacity: 100, price: 1200.00}
    }
    ↓
booking-form.html
└── Dynamically renders class cards
    ↓
User sees actual classes with admin-configured prices
```

## Example Scenarios

### Scenario 1: Express Train with Premium Pricing
- Train: Express 101
- Classes: First Class (30 seats), Second Class (70 seats)
- Admin sets pricing for morning schedule:
  - First Class: Rs. 2500
  - Second Class: Rs. 1800
- User sees these exact classes and prices

### Scenario 2: Economy Train with Budget Pricing
- Train: Local 205
- Classes: Second Class (100 seats), Third Class (150 seats)
- Admin sets pricing:
  - Second Class: Rs. 800
  - Third Class: Rs. 400
- User sees only Second and Third Class (no First Class option)

### Scenario 3: No Pricing Set (Fallback)
- If admin doesn't set pricing, system uses defaults:
  - First Class: Rs. 1500
  - Second Class: Rs. 1000
  - Third Class: Rs. 500

## Testing Instructions

### 1. Verify Train Classes are Configured
```
Navigate to: /admin/trains
- Click "Edit" on a train
- Ensure train has classes configured (e.g., First Class: 50, Second Class: 100)
- If not, add classes and save
```

### 2. Create Schedule with Pricing
```
Navigate to: /admin/schedules/add
1. Select the train
2. System will auto-load class pricing fields
3. Set price for each class
4. Complete other schedule details
5. Save schedule
```

### 3. Test Booking Form
```
Navigate to: /search-trains
1. Search for trains
2. Click "Book" on a schedule
3. Verify:
   ✓ Only train's actual classes are shown
   ✓ Prices match what admin set
   ✓ Capacity is displayed for each class
   ✓ Selecting class updates total price correctly
   ✓ Multiple quantities calculate correctly
```

## Technical Details

### Models Involved

1. **Train.java**
   - `classesJson`: Stores class names and capacities
   - `getClasses()`: Returns `Map<String, Integer>`

2. **Schedule.java**
   - `pricingJson`: Stores class-specific pricing
   - `getPricing()`: Returns `Map<String, BigDecimal>`
   - `setPricing()`: Saves pricing map as JSON

3. **Booking.java**
   - `ticketClass`: Selected class name
   - `fare`: Calculated from schedule pricing

### Key Methods

1. **BookingController.newBooking()**
   - Loads schedule
   - Extracts train classes and schedule pricing
   - Builds combined classInfo map
   - Passes to view

2. **BookingService.calculateFare()**
   - Reads price from schedule.getPricing()
   - Falls back to defaults if not found
   - Returns BigDecimal fare

## Benefits

1. **Flexibility**: Admin can set different prices for same train on different schedules
2. **Accuracy**: User sees actual available classes, not hardcoded options
3. **Transparency**: Capacity information helps users understand availability
4. **Scalability**: Easy to add new class types without code changes
5. **Business Value**: Different pricing for peak/off-peak schedules

## Future Enhancements

1. **Dynamic Capacity Check**: Show remaining seats per class in real-time
2. **Class-Based Seat Maps**: Different seat layouts for different classes
3. **Seasonal Pricing**: Automatic price adjustments based on date
4. **Discount Codes**: Apply discounts to specific classes
5. **Class Upgrades**: Allow users to upgrade booking to higher class

## Troubleshooting

### Issue: "No ticket classes available" message
**Cause**: Train has no classes configured
**Solution**: Go to /admin/trains, edit the train, add classes

### Issue: Prices showing as 0.00
**Cause**: Schedule has no pricing set
**Solution**: Edit schedule, set prices for each class, or rely on defaults

### Issue: Classes not showing
**Cause**: Train's classesJson is null or empty
**Solution**: Edit train and configure classes with capacities

### Issue: Price not updating when selecting class
**Cause**: JavaScript error or data attributes not set
**Solution**: Check browser console, ensure data-price attributes exist

## Code Locations

| Component | File Path |
|-----------|-----------|
| Controller Logic | `RailLinkWB/RailLink/demo/src/main/java/com/raillink/controller/BookingController.java` |
| Booking Form HTML | `RailLinkWB/RailLink/demo/src/main/resources/templates/booking-form.html` |
| Train Model | `RailLinkWB/RailLink/demo/src/main/java/com/raillink/model/Train.java` |
| Schedule Model | `RailLinkWB/RailLink/demo/src/main/java/com/raillink/model/Schedule.java` |
| Fare Calculation | `RailLinkWB/RailLink/demo/src/main/java/com/raillink/service/BookingService.java` |
| Schedule Form | `RailLinkWB/RailLink/demo/src/main/resources/templates/admin/schedule-form.html` |

## Summary

The implementation successfully makes the booking form dynamic, displaying only the train classes configured by admin with schedule-specific pricing and capacity information. This provides a better user experience and greater flexibility for the railway management system.

