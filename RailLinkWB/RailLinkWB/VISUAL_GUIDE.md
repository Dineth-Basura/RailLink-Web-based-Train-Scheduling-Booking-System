# Visual Guide: Dynamic Train Classes & Pricing

## Before vs After Comparison

### BEFORE Implementation

```
┌─────────────────────────────────────────────────────────┐
│          Booking Form (HARDCODED)                       │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐   │
│  │ First Class │  │Second Class │  │ Third Class │   │
│  │ Rs. 1500    │  │ Rs. 1000    │  │  Rs. 500    │   │
│  │ (hardcoded) │  │ (hardcoded) │  │ (hardcoded) │   │
│  └─────────────┘  └─────────────┘  └─────────────┘   │
│                                                         │
│  ❌ Same for ALL trains                                 │
│  ❌ Same for ALL schedules                              │
│  ❌ No capacity info                                    │
│  ❌ No flexibility                                      │
└─────────────────────────────────────────────────────────┘
```

### AFTER Implementation

```
┌─────────────────────────────────────────────────────────┐
│       Booking Form (DYNAMIC - Schedule ID: 5)           │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  Train: Express 101 (configured with 2 classes)        │
│  Schedule: Morning Express - 8:00 AM                    │
│                                                         │
│  ┌────────────────────┐  ┌────────────────────┐       │
│  │   First Class      │  │  Second Class      │       │
│  │   Rs. 2500.00      │  │  Rs. 1500.00       │       │
│  │   50 seats         │  │  100 seats         │       │
│  │   (from admin)     │  │  (from admin)      │       │
│  └────────────────────┘  └────────────────────┘       │
│                                                         │
│  ✅ Unique to THIS train                                │
│  ✅ Pricing set by admin for THIS schedule             │
│  ✅ Shows capacity                                      │
│  ✅ Flexible per schedule                               │
└─────────────────────────────────────────────────────────┘
```

---

## Data Flow Visualization

### Step 1: Admin Configures Train

```
┌──────────────────────────────────────┐
│   Admin Panel - Train Configuration  │
├──────────────────────────────────────┤
│                                      │
│  Train Name: Express 101             │
│                                      │
│  Configure Classes:                  │
│  ┌────────────────────────────────┐ │
│  │ Class Name      │ Capacity     │ │
│  ├────────────────────────────────┤ │
│  │ First Class     │ 50 seats     │ │
│  │ Second Class    │ 100 seats    │ │
│  │ Third Class     │ 150 seats    │ │
│  └────────────────────────────────┘ │
│                                      │
│  [Save Train] ──────────────────────────┐
└──────────────────────────────────────┘  │
                                          │
                                          ▼
                             ┌─────────────────────────┐
                             │   Database: trains      │
                             │  classesJson:           │
                             │  {                      │
                             │   "First Class": 50,    │
                             │   "Second Class": 100,  │
                             │   "Third Class": 150    │
                             │  }                      │
                             └─────────────────────────┘
```

### Step 2: Admin Creates Schedule with Pricing

```
┌──────────────────────────────────────┐
│  Admin Panel - Schedule Creation     │
├──────────────────────────────────────┤
│                                      │
│  Select Train: Express 101           │
│  Select Route: Colombo - Kandy       │
│  Departure: 2025-10-15 08:00         │
│                                      │
│  Set Pricing for Classes:            │
│  ┌────────────────────────────────┐ │
│  │ Class Name      │ Price (LKR)  │ │
│  ├────────────────────────────────┤ │
│  │ First Class     │ 2500.00      │ │
│  │ Second Class    │ 1500.00      │ │
│  │ Third Class     │ 800.00       │ │
│  └────────────────────────────────┘ │
│                                      │
│  [Save Schedule] ────────────────────────┐
└──────────────────────────────────────┘   │
                                           │
                                           ▼
                              ┌─────────────────────────┐
                              │ Database: schedules     │
                              │ pricingJson:            │
                              │ {                       │
                              │  "First Class": 2500,   │
                              │  "Second Class": 1500,  │
                              │  "Third Class": 800     │
                              │ }                       │
                              └─────────────────────────┘
```

### Step 3: User Views Booking Form

```
┌──────────────────────────────────────┐
│   User searches trains               │
│   Clicks "Book Now" on Schedule #5   │
└──────────────────────────────────────┘
                │
                ▼
┌──────────────────────────────────────┐
│  BookingController.newBooking()      │
├──────────────────────────────────────┤
│                                      │
│  1. Load Schedule (ID: 5)            │
│     ↓                                │
│  2. Get Train Classes:               │
│     schedule.getTrain().getClasses() │
│     → {First: 50, Second: 100,       │
│        Third: 150}                   │
│     ↓                                │
│  3. Get Schedule Pricing:            │
│     schedule.getPricing()            │
│     → {First: 2500, Second: 1500,    │
│        Third: 800}                   │
│     ↓                                │
│  4. Combine into classInfo:          │
│     {                                │
│       "First Class": {               │
│         capacity: 50,                │
│         price: 2500                  │
│       },                             │
│       "Second Class": {              │
│         capacity: 100,               │
│         price: 1500                  │
│       },                             │
│       "Third Class": {               │
│         capacity: 150,               │
│         price: 800                   │
│       }                              │
│     }                                │
│     ↓                                │
│  5. Pass to View                     │
└──────────────────────────────────────┘
                │
                ▼
┌──────────────────────────────────────┐
│   booking-form.html (Thymeleaf)      │
├──────────────────────────────────────┤
│                                      │
│  th:each="entry : ${classInfo}"      │
│                                      │
│  Renders:                            │
│  ┌────────────────┐                 │
│  │ First Class    │                 │
│  │ Rs. 2500.00    │                 │
│  │ 50 seats       │                 │
│  └────────────────┘                 │
│  ┌────────────────┐                 │
│  │ Second Class   │                 │
│  │ Rs. 1500.00    │                 │
│  │ 100 seats      │                 │
│  └────────────────┘                 │
│  ┌────────────────┐                 │
│  │ Third Class    │                 │
│  │ Rs. 800.00     │                 │
│  │ 150 seats      │                 │
│  └────────────────┘                 │
└──────────────────────────────────────┘
```

### Step 4: User Selects and Books

```
┌──────────────────────────────────────┐
│  User Interaction                    │
├──────────────────────────────────────┤
│                                      │
│  1. Selects: Second Class            │
│  2. Quantity: 3 tickets              │
│                                      │
│  JavaScript calculates:              │
│  Price = 1500.00                     │
│  Quantity = 3                        │
│  Total = 1500.00 × 3 = 4500.00       │
│                                      │
│  Display:                            │
│  ┌────────────────────────────────┐ │
│  │  Total Amount                  │ │
│  │  Rs. 4500.00                   │ │
│  │  ────────────────────────────  │ │
│  │  3 ticket(s) × Rs. 1500.00     │ │
│  └────────────────────────────────┘ │
│                                      │
│  [Confirm Booking] ──────────────────────┐
└──────────────────────────────────────┘   │
                                           │
                                           ▼
                              ┌─────────────────────────┐
                              │ Database: bookings      │
                              │ ticket_class: "Second   │
                              │               Class"    │
                              │ fare: 4500.00           │
                              │ status: CONFIRMED       │
                              │ seat_number: Auto       │
                              └─────────────────────────┘
```

---

## Real-World Example Scenarios

### Scenario 1: Premium Express Train

```
════════════════════════════════════════════════════════════
              TRAIN: Viceroy Special Express
════════════════════════════════════════════════════════════

Admin Configuration:
─────────────────────
Train Classes:
  ┌───────────────┬──────────────┐
  │ First Class   │ 40 seats     │
  │ Second Class  │ 60 seats     │
  └───────────────┴──────────────┘

Schedule: Morning Business Express (6:00 AM)
Pricing:
  ┌───────────────┬──────────────┐
  │ First Class   │ Rs. 3500.00  │
  │ Second Class  │ Rs. 2200.00  │
  └───────────────┴──────────────┘

User Sees in Booking Form:
─────────────────────────────
  ╔═══════════════════╗  ╔═══════════════════╗
  ║   First Class     ║  ║  Second Class     ║
  ║                   ║  ║                   ║
  ║  Rs. 3500.00      ║  ║  Rs. 2200.00      ║
  ║  40 seats         ║  ║  60 seats         ║
  ║                   ║  ║                   ║
  ║  Premium comfort  ║  ║  Comfortable      ║
  ╚═══════════════════╝  ╚═══════════════════╝

Note: No Third Class option (not configured for this train)
════════════════════════════════════════════════════════════
```

### Scenario 2: Local Commuter Train

```
════════════════════════════════════════════════════════════
              TRAIN: Local Commuter 205
════════════════════════════════════════════════════════════

Admin Configuration:
─────────────────────
Train Classes:
  ┌───────────────┬──────────────┐
  │ Second Class  │ 120 seats    │
  │ Third Class   │ 200 seats    │
  └───────────────┴──────────────┘

Schedule: Evening Commuter (5:30 PM)
Pricing:
  ┌───────────────┬──────────────┐
  │ Second Class  │ Rs. 600.00   │
  │ Third Class   │ Rs. 350.00   │
  └───────────────┴──────────────┘

User Sees in Booking Form:
─────────────────────────────
  ╔═══════════════════╗  ╔═══════════════════╗
  ║  Second Class     ║  ║   Third Class     ║
  ║                   ║  ║                   ║
  ║  Rs. 600.00       ║  ║  Rs. 350.00       ║
  ║  120 seats        ║  ║  200 seats        ║
  ║                   ║  ║                   ║
  ║  Comfortable      ║  ║  Standard         ║
  ╚═══════════════════╝  ╚═══════════════════╝

Note: No First Class option (not available in local trains)
════════════════════════════════════════════════════════════
```

### Scenario 3: Peak vs Off-Peak Pricing (Same Train)

```
════════════════════════════════════════════════════════════
       TRAIN: Intercity Express (Same Train, Different Prices)
════════════════════════════════════════════════════════════

Schedule A: Peak Hour (8:00 AM)
─────────────────────────────────
  ╔═══════════════════╗  ╔═══════════════════╗
  ║   First Class     ║  ║  Second Class     ║
  ║  Rs. 2500.00      ║  ║  Rs. 1500.00      ║
  ║  (Peak Pricing)   ║  ║  (Peak Pricing)   ║
  ╚═══════════════════╝  ╚═══════════════════╝

Schedule B: Off-Peak (2:00 PM)
─────────────────────────────────
  ╔═══════════════════╗  ╔═══════════════════╗
  ║   First Class     ║  ║  Second Class     ║
  ║  Rs. 2000.00      ║  ║  Rs. 1200.00      ║
  ║  (Off-Peak)       ║  ║  (Off-Peak)       ║
  ╚═══════════════════╝  ╚═══════════════════╝

Same train, different schedules = different prices! ✅
════════════════════════════════════════════════════════════
```

---

## UI State Transitions

### 1. Initial Load

```
┌─────────────────────────────────────┐
│  Select Ticket Class                │
├─────────────────────────────────────┤
│                                     │
│  [  First Class  ]  [ Second Class ]│
│     Rs. 2500.00        Rs. 1500.00  │
│     50 seats           100 seats    │
│                                     │
│  No class selected yet              │
└─────────────────────────────────────┘
```

### 2. User Clicks First Class

```
┌─────────────────────────────────────┐
│  Select Ticket Class                │
├─────────────────────────────────────┤
│                                     │
│  [✓ First Class ]  [ Second Class ] │
│     Rs. 2500.00 ✨    Rs. 1500.00   │
│     50 seats           100 seats    │
│     ▲ Selected!                     │
│                                     │
│  ┌───────────────────────────────┐ │
│  │ Total Amount                  │ │
│  │ Rs. 2500.00                   │ │
│  │ 1 ticket(s) × Rs. 2500.00     │ │
│  └───────────────────────────────┘ │
└─────────────────────────────────────┘
```

### 3. User Increases Quantity to 3

```
┌─────────────────────────────────────┐
│  Select Ticket Class                │
├─────────────────────────────────────┤
│                                     │
│  [✓ First Class ]  [ Second Class ] │
│     Rs. 2500.00 ✨    Rs. 1500.00   │
│     50 seats           100 seats    │
│                                     │
│  Number of Tickets:                 │
│  [  - ]  [ 3 ]  [ + ]               │
│                                     │
│  ┌───────────────────────────────┐ │
│  │ Total Amount                  │ │
│  │ Rs. 7500.00 💰                │ │
│  │ 3 ticket(s) × Rs. 2500.00     │ │
│  └───────────────────────────────┘ │
└─────────────────────────────────────┘
```

### 4. User Changes to Second Class

```
┌─────────────────────────────────────┐
│  Select Ticket Class                │
├─────────────────────────────────────┤
│                                     │
│  [  First Class ]  [✓ Second Class ]│
│     Rs. 2500.00       Rs. 1500.00 ✨│
│     50 seats          100 seats     │
│                         ▲ Selected! │
│  Number of Tickets:                 │
│  [  - ]  [ 3 ]  [ + ]               │
│                                     │
│  ┌───────────────────────────────┐ │
│  │ Total Amount                  │ │
│  │ Rs. 4500.00 💰                │ │
│  │ 3 ticket(s) × Rs. 1500.00     │ │
│  └───────────────────────────────┘ │
└─────────────────────────────────────┘
```

---

## Error Handling Visualization

### Case 1: No Classes Configured

```
┌─────────────────────────────────────┐
│  Select Ticket Class                │
├─────────────────────────────────────┤
│                                     │
│      🚫                             │
│                                     │
│  No ticket classes available        │
│  for this train                     │
│                                     │
│  Please contact administrator       │
│                                     │
└─────────────────────────────────────┘
```

### Case 2: Schedule with Default Pricing

```
┌─────────────────────────────────────┐
│  Select Ticket Class                │
├─────────────────────────────────────┤
│  ℹ️ Using default pricing           │
│                                     │
│  [  First Class  ]  [ Second Class ]│
│     Rs. 1500.00        Rs. 1000.00  │
│     (default)          (default)    │
│     50 seats           100 seats    │
│                                     │
└─────────────────────────────────────┘
```

---

## Mobile Responsive Design

### Desktop View (3 columns)

```
┌───────────────────────────────────────────────────┐
│                                                   │
│  [ First Class ]  [ Second Class ]  [ Third Class]│
│   Rs. 2500.00       Rs. 1500.00       Rs. 800.00 │
│   50 seats          100 seats         150 seats  │
│                                                   │
└───────────────────────────────────────────────────┘
```

### Mobile View (Stacked)

```
┌──────────────────┐
│                  │
│  [ First Class ] │
│   Rs. 2500.00    │
│   50 seats       │
│                  │
├──────────────────┤
│                  │
│ [ Second Class ] │
│   Rs. 1500.00    │
│   100 seats      │
│                  │
├──────────────────┤
│                  │
│  [ Third Class ] │
│   Rs. 800.00     │
│   150 seats      │
│                  │
└──────────────────┘
```

---

## Legend

```
✅ = Feature Working
❌ = Previous Limitation  
✨ = Selected/Active
💰 = Price Calculated
🚫 = Error/Not Available
ℹ️ = Information
⚠️ = Warning
```

---

## Quick Reference

### Admin Steps
1. Configure train → Set classes & capacities
2. Create schedule → Set pricing per class
3. Save → Data stored in database

### User Experience
1. Search trains
2. Select schedule
3. View booking form → See dynamic classes
4. Select class & quantity → See total
5. Confirm → Booking created with correct fare

### Developer View
1. Controller extracts data from models
2. Combines train classes + schedule pricing
3. Passes to view as `classInfo` map
4. Thymeleaf renders dynamically
5. JavaScript handles interactions

---

This visual guide should help understand how the dynamic train classes and pricing system works throughout the application.

