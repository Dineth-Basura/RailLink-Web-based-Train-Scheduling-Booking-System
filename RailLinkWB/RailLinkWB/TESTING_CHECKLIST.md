# Testing Checklist - Dynamic Train Classes & Pricing

## Quick Test Guide

### Prerequisites
✓ Application is running on `http://localhost:8080`
✓ Database is configured and running
✓ You have admin login credentials

---

## Test 1: Configure Train with Classes

**Steps:**
1. Login as admin
2. Navigate to: `http://localhost:8080/admin/trains`
3. Click "Add New Train" or "Edit" existing train
4. Configure train classes:
   - **Example Setup:**
     - First Class: 50 seats
     - Second Class: 100 seats
     - Third Class: 150 seats
5. Save train
6. **Expected Result**: Train saved successfully with classes

---

## Test 2: Create Schedule with Custom Pricing

**Steps:**
1. Navigate to: `http://localhost:8080/admin/schedules/add`
2. Fill in schedule details:
   - Select the train you configured
   - Choose a route
   - Set departure/arrival times
3. Set pricing for each class:
   - **Example:**
     - First Class: Rs. 2500
     - Second Class: Rs. 1500
     - Third Class: Rs. 800
4. Save schedule
5. **Expected Result**: Schedule created with custom pricing

---

## Test 3: View Booking Form with Dynamic Classes

**Steps:**
1. Logout from admin (or open incognito window)
2. Login as regular user (or create new account)
3. Navigate to: `http://localhost:8080/search-trains`
4. Search for trains
5. Find the schedule you created
6. Click "Book Now" button
7. You'll be redirected to: `http://localhost:8080/bookings/new/{scheduleId}`

**Expected Results:**
✓ Only the train classes you configured are displayed (First, Second, Third)
✓ Each class shows the custom price you set (2500, 1500, 800)
✓ Each class shows capacity (50 seats, 100 seats, 150 seats)
✓ No hardcoded classes appear
✓ Layout is responsive and styled correctly

**Screenshot Verification:**
- [ ] Class cards display correctly
- [ ] Prices match admin configuration
- [ ] Capacity information is visible
- [ ] Check icon appears when class is selected

---

## Test 4: Verify Price Calculations

**Steps:**
1. On booking form, select "First Class" (Rs. 2500)
2. Set quantity to 1
3. **Expected**: Total shows Rs. 2500.00
4. Increase quantity to 3
5. **Expected**: Total shows Rs. 7500.00
6. Change to "Third Class" (Rs. 800)
7. **Expected**: Total shows Rs. 2400.00 (3 × 800)

**Verification Points:**
- [ ] Price updates immediately when class changes
- [ ] Price calculates correctly for different quantities
- [ ] Price breakdown shows: "3 ticket(s) × Rs. 800.00"
- [ ] Decimal formatting is correct (2 decimal places)

---

## Test 5: Complete a Booking

**Steps:**
1. Select a class (e.g., Second Class)
2. Choose quantity (e.g., 2 tickets)
3. Click "Confirm Booking"
4. **Expected**: Redirected to booking success page
5. Verify booking details show:
   - Correct class selected
   - Correct total fare (quantity × price)
   - Seat numbers assigned

---

## Test 6: Test Different Scenarios

### Scenario A: Train with Only 2 Classes
1. Create/edit train with only "First Class" and "Second Class"
2. Create schedule for this train
3. View booking form
4. **Expected**: Only 2 class options appear (no Third Class)

### Scenario B: Schedule Without Custom Pricing
1. Create schedule but don't set custom pricing (skip pricing fields)
2. View booking form
3. **Expected**: Default prices used:
   - First Class: Rs. 1500
   - Second Class: Rs. 1000
   - Third Class: Rs. 500

### Scenario C: Train with No Classes
1. Create/edit train without configuring any classes
2. Create schedule for this train
3. View booking form
4. **Expected**: Error message: "No ticket classes available for this train"

---

## Test 7: Verify Database Persistence

**Steps:**
1. Create schedule with custom pricing
2. Complete a booking
3. Check booking in database:
   ```sql
   SELECT * FROM bookings ORDER BY booking_date DESC LIMIT 1;
   ```
4. **Expected**: 
   - `ticket_class` column shows selected class (e.g., "Second Class")
   - `fare` column shows correct price (e.g., 1500.00)

---

## Test 8: Admin View of Bookings

**Steps:**
1. Login as admin
2. Navigate to: `http://localhost:8080/admin/bookings`
3. Find bookings made in previous tests
4. **Expected**: 
   - Ticket class is displayed
   - Fare amount matches schedule pricing
   - All booking details are correct

---

## Test 9: Multiple Schedules Same Train

**Purpose**: Verify different schedules can have different pricing

**Steps:**
1. Create Schedule A for Train X:
   - First Class: Rs. 2000
   - Second Class: Rs. 1200
2. Create Schedule B for same Train X:
   - First Class: Rs. 2500 (peak hour pricing)
   - Second Class: Rs. 1500
3. View booking form for Schedule A
4. **Expected**: Shows Rs. 2000 for First Class
5. View booking form for Schedule B
6. **Expected**: Shows Rs. 2500 for First Class

**Verification**: ✓ Different schedules can have different pricing for same train

---

## Test 10: UI Responsiveness

**Steps:**
1. Open booking form on desktop
2. Verify class cards display in 3-column grid
3. Open same page on mobile device (or resize browser)
4. **Expected**: 
   - Class cards stack vertically
   - All information remains readable
   - Buttons remain accessible

---

## Common Issues & Solutions

### Issue 1: Classes Not Showing
**Problem**: Booking form shows "No ticket classes available"
**Solution**: 
- Go to `/admin/trains`
- Edit the train used in schedule
- Add classes with capacities
- Save train
- Refresh booking page

### Issue 2: Prices Show as 0.00
**Problem**: All prices display as Rs. 0.00
**Solution**:
- Go to `/admin/schedules`
- Edit the schedule
- Set pricing for each class
- Save schedule
- Refresh booking page

### Issue 3: Hardcoded Classes Still Showing
**Problem**: Still seeing old hardcoded classes
**Solution**:
- Clear browser cache (Ctrl+Shift+Del)
- Hard refresh (Ctrl+F5)
- Check if using correct schedule ID in URL

### Issue 4: JavaScript Errors
**Problem**: Total price not updating
**Solution**:
- Open browser console (F12)
- Check for JavaScript errors
- Verify data attributes exist on class cards
- Ensure Lucide icons loaded

---

## API Testing (Optional)

### Test Train API
```bash
# Get train details
curl http://localhost:8080/api/admin/trains/1

# Expected response includes classes:
{
  "id": 1,
  "name": "Express 101",
  "classes": {
    "First Class": 50,
    "Second Class": 100
  },
  "capacity": 150
}
```

### Test Schedule API
```bash
# Get schedule details
curl http://localhost:8080/api/admin/schedules/5

# Expected response includes pricing:
{
  "id": 5,
  "pricingJson": "{\"First Class\":2500,\"Second Class\":1500}"
}
```

---

## Performance Testing

### Load Test Booking Form
1. Open booking form multiple times quickly
2. **Expected**: Page loads in < 2 seconds
3. No errors in console
4. All dynamic content renders correctly

---

## Security Testing

### Test Authorization
1. Logout completely
2. Try to access: `http://localhost:8080/bookings/new/5` directly
3. **Expected**: Shows login prompt or "Login Required" message
4. Cannot complete booking without authentication

---

## Accessibility Testing

1. **Keyboard Navigation**:
   - Tab through form fields
   - Use arrow keys to select class options
   - Press Space/Enter to toggle selections

2. **Screen Reader**:
   - Labels are properly associated with inputs
   - Price information is readable

3. **Color Contrast**:
   - Selected class has sufficient contrast
   - Text is readable on all backgrounds

---

## Final Verification Checklist

- [ ] Train classes dynamically loaded from database
- [ ] Schedule-specific pricing applied correctly
- [ ] Capacity information displayed for each class
- [ ] Price calculations accurate
- [ ] Total price updates in real-time
- [ ] Decimal formatting correct (2 places)
- [ ] Booking successfully creates with correct fare
- [ ] No hardcoded classes remain
- [ ] Responsive design works on mobile
- [ ] Error handling for missing data
- [ ] Default prices work when schedule pricing not set
- [ ] Multiple schedules can have different pricing
- [ ] UI matches design system (colors, fonts, spacing)

---

## Browser Compatibility

Test on:
- [ ] Chrome (latest)
- [ ] Firefox (latest)
- [ ] Edge (latest)
- [ ] Safari (if available)
- [ ] Mobile browsers

---

## Regression Testing

Ensure existing features still work:
- [ ] Search trains functionality
- [ ] Filter by route and date
- [ ] View train schedule
- [ ] Cancel booking
- [ ] View booking history
- [ ] Admin dashboard statistics
- [ ] Other admin functions

---

## Sign-Off

| Role | Name | Date | Status |
|------|------|------|--------|
| Developer | | | |
| Tester | | | |
| Admin User | | | |
| Regular User | | | |

---

## Notes

- Document any issues found during testing
- Take screenshots of successful tests
- Record any performance issues
- Note browser-specific problems
- Suggest improvements or enhancements

