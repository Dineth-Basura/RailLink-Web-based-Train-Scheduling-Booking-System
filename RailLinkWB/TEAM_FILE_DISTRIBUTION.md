# RailLink Project - Team File Distribution

## Project Overview
This is a Spring Boot railway management system with 6 team members, each responsible for specific modules.

## Team Member Assignments

---

## 1. **User Authentication Management & Announcement Management**
**Member:** Authentication & Announcement Specialist

### Backend Files:
**Models:**
- `src/main/java/com/raillink/model/User.java`
- `src/main/java/com/raillink/model/Role.java`
- `src/main/java/com/raillink/model/Announcement.java`

**Controllers:**
- `src/main/java/com/raillink/controller/AuthController.java`
- `src/main/java/com/raillink/controller/PasswordResetController.java`
- `src/main/java/com/raillink/controller/ProfileController.java`
- `src/main/java/com/raillink/controller/ProfilePageController.java`

**Services:**
- `src/main/java/com/raillink/service/UserService.java`
- `src/main/java/com/raillink/service/UserDetailsServiceImpl.java`
- `src/main/java/com/raillink/service/AnnouncementService.java`

**Repositories:**
- `src/main/java/com/raillink/repository/UserRepository.java`
- `src/main/java/com/raillink/repository/AnnouncementRepository.java`

**Configuration:**
- `src/main/java/com/raillink/config/SecurityConfig.java`

### Frontend Files:
**Templates:**
- `src/main/resources/templates/login.html`
- `src/main/resources/templates/register.html`
- `src/main/resources/templates/forgot-password.html`
- `src/main/resources/templates/reset-password.html`
- `src/main/resources/templates/profile.html`
- `src/main/resources/templates/admin/announcement-form.html`
- `src/main/resources/templates/admin/announcements.html`
- `src/main/resources/templates/admin/user-form.html`
- `src/main/resources/templates/admin/users.html`

---

## 2. **Train Management**
**Member:** Train Management Specialist

### Backend Files:
**Models:**
- `src/main/java/com/raillink/model/Train.java`

**Controllers:**
- `src/main/java/com/raillink/controller/AdminController.java` (train-related methods)

**Services:**
- `src/main/java/com/raillink/service/TrainService.java`

**Repositories:**
- `src/main/java/com/raillink/repository/TrainRepository.java`

### Frontend Files:
**Templates:**
- `src/main/resources/templates/admin/train-form.html`
- `src/main/resources/templates/admin/trains.html`

---

## 3. **Schedule Management**
**Member:** Schedule Management Specialist

### Backend Files:
**Models:**
- `src/main/java/com/raillink/model/Schedule.java`
- `src/main/java/com/raillink/model/ScheduleStation.java`

**Controllers:**
- `src/main/java/com/raillink/controller/AdminController.java` (schedule-related methods)
- `src/main/java/com/raillink/controller/ScheduleSseController.java`

**Services:**
- `src/main/java/com/raillink/service/ScheduleService.java`
- `src/main/java/com/raillink/service/ScheduleStationService.java`
- `src/main/java/com/raillink/service/ScheduleUpdateBroadcaster.java`

**Repositories:**
- `src/main/java/com/raillink/repository/ScheduleRepository.java`
- `src/main/java/com/raillink/repository/ScheduleStationRepository.java`

### Frontend Files:
**Templates:**
- `src/main/resources/templates/admin/schedule-form.html`
- `src/main/resources/templates/admin/schedules.html`
- `src/main/resources/templates/search-trains.html`
- `src/main/resources/templates/search-results.html`

---

## 4. **Booking & PDF Tickets Management**
**Member:** Booking & PDF Specialist

### Backend Files:
**Models:**
- `src/main/java/com/raillink/model/Booking.java`

**Controllers:**
- `src/main/java/com/raillink/controller/BookingController.java`

**Services:**
- `src/main/java/com/raillink/service/BookingService.java`
- `src/main/java/com/raillink/service/PdfService.java`

**Repositories:**
- `src/main/java/com/raillink/repository/BookingRepository.java`

### Frontend Files:
**Templates:**
- `src/main/resources/templates/booking-form.html`
- `src/main/resources/templates/booking-success.html`
- `src/main/resources/templates/edit-booking.html`
- `src/main/resources/templates/my-bookings.html`
- `src/main/resources/templates/ticket.html`
- `src/main/resources/templates/admin/booking-edit-form.html`
- `src/main/resources/templates/admin/bookings.html`

---

## 5. **Station Management**
**Member:** Station Management Specialist

### Backend Files:
**Models:**
- `src/main/java/com/raillink/model/Station.java`

**Controllers:**
- `src/main/java/com/raillink/controller/AdminController.java` (station-related methods)

**Services:**
- `src/main/java/com/raillink/service/StationService.java`

**Repositories:**
- `src/main/java/com/raillink/repository/StationRepository.java`

### Frontend Files:
**Templates:**
- `src/main/resources/templates/admin/station-form.html`
- `src/main/resources/templates/admin/stations.html`

---

## 6. **Route Network Management**
**Member:** Route Network Specialist

### Backend Files:
**Models:**
- `src/main/java/com/raillink/model/Route.java`

**Controllers:**
- `src/main/java/com/raillink/controller/AdminController.java` (route-related methods)

**Services:**
- `src/main/java/com/raillink/service/RouteService.java`

**Repositories:**
- `src/main/java/com/raillink/repository/RouteRepository.java`

### Frontend Files:
**Templates:**
- `src/main/resources/templates/admin/route-form.html`
- `src/main/resources/templates/admin/routes.html`

---

---

## **ADMIN FUNCTIONALITY DISTRIBUTION**

The admin functionality is now divided among the 6 team members based on their core responsibilities:

### **1. User Authentication Management & Announcement Management - Admin Responsibilities**
**Member:** Authentication & Announcement Specialist

**Admin Controller Methods:**
- `/admin/dashboard` - Dashboard overview (shared responsibility)
- `/admin/announcements` - List announcements
- `/admin/announcements/add` - Add announcement form
- `/admin/announcements/edit/{id}` - Edit announcement form
- `/admin/announcements/save` - Save announcement
- `/admin/announcements/delete/{id}` - Delete announcement
- `/admin/users` - List users
- `/admin/users/add` - Add user form
- `/admin/users/edit/{id}` - Edit user form
- `/admin/users/save` - Save user
- `/admin/users/update-role` - Update user role
- `/admin/users/delete/{id}` - Delete user

**Admin Templates:**
- `src/main/resources/templates/admin/dashboard.html` (shared)
- `src/main/resources/templates/admin/announcement-form.html`
- `src/main/resources/templates/admin/announcements.html`
- `src/main/resources/templates/admin/user-form.html`
- `src/main/resources/templates/admin/users.html`

---

### **2. Train Management - Admin Responsibilities**
**Member:** Train Management Specialist

**Admin Controller Methods:**
- `/admin/trains` - List trains
- `/admin/trains/add` - Add train form
- `/admin/trains/edit/{id}` - Edit train form
- `/admin/trains/save` - Save train
- `/admin/trains/delete/{id}` - Delete train

**Admin Templates:**
- `src/main/resources/templates/admin/train-form.html`
- `src/main/resources/templates/admin/trains.html`

---

### **3. Schedule Management - Admin Responsibilities**
**Member:** Schedule Management Specialist

**Admin Controller Methods:**
- `/admin/schedules` - List schedules
- `/admin/schedules/add` - Add schedule form
- `/admin/schedules/edit/{id}` - Edit schedule form
- `/admin/schedules/save` - Save schedule (including daily schedule creation)
- `/admin/schedules/delete/{id}` - Delete schedule

**Admin Templates:**
- `src/main/resources/templates/admin/schedule-form.html`
- `src/main/resources/templates/admin/schedules.html`

---

### **4. Booking & PDF Tickets Management - Admin Responsibilities**
**Member:** Booking & PDF Specialist

**Admin Controller Methods:**
- `/admin/bookings` - List bookings (with search functionality)
- `/admin/bookings/edit/{id}` - Edit booking form
- `/admin/bookings/update` - Update booking
- `/admin/bookings/create` - Create booking
- `/admin/bookings/change-passenger/{id}` - Change passenger
- `/admin/bookings/cancel/{id}` - Cancel booking
- `/admin/bookings/delete/{id}` - Delete booking
- `/admin/bookings/create-test` - Create test booking

**Admin Templates:**
- `src/main/resources/templates/admin/booking-edit-form.html`
- `src/main/resources/templates/admin/bookings.html`

---

### **5. Station Management - Admin Responsibilities**
**Member:** Station Management Specialist

**Admin Controller Methods:**
- `/admin/stations` - List stations
- `/admin/stations/add` - Add station form
- `/admin/stations/edit/{id}` - Edit station form
- `/admin/stations/save` - Save station
- `/admin/stations/delete/{id}` - Delete station

**Admin Templates:**
- `src/main/resources/templates/admin/station-form.html`
- `src/main/resources/templates/admin/stations.html`

---

### **6. Route Network Management - Admin Responsibilities**
**Member:** Route Network Specialist

**Admin Controller Methods:**
- `/admin/routes` - List routes
- `/admin/routes/add` - Add route form
- `/admin/routes/edit/{id}` - Edit route form
- `/admin/routes/save` - Save route
- `/admin/routes/delete/{id}` - Delete route

**Admin Templates:**
- `src/main/resources/templates/admin/route-form.html`
- `src/main/resources/templates/admin/routes.html`

---

## **Shared Files (All Members Need Access)**

### Core Application Files:
- `src/main/java/com/raillink/RailLinkApplication.java`
- `src/main/java/com/raillink/config/GlobalModelAttributes.java`
- `src/main/java/com/raillink/config/WebConfig.java`
- `src/main/java/com/raillink/service/DataInitializationService.java`

### Shared Controllers:
- `src/main/java/com/raillink/controller/HomeController.java`
- `src/main/java/com/raillink/controller/StaffController.java`
- `src/main/java/com/raillink/controller/StaffDashboardController.java`
- `src/main/java/com/raillink/controller/StaffApiController.java`
- `src/main/java/com/raillink/controller/DbHealthController.java`
- `src/main/java/com/raillink/controller/TestController.java`

### AdminController.java - Method Assignments (Divided Among All 6 Members):

**🔹 Member 1 - Authentication & Announcement Management:**
- `GET /api/admin/trains` - getAllTrains() *(Train listing for announcements)*
- `GET /api/admin/stations` - getAllStations() *(Station listing for announcements)*
- `GET /api/admin/routes` - getAllRoutes() *(Route listing for announcements)*
- `GET /api/admin/schedules` - getAllSchedules() *(Schedule listing for announcements)*

**🔹 Member 2 - Train Management:**
- `GET /api/admin/trains/{id}` - getTrain()
- `POST /api/admin/trains` - createTrain()
- `PUT /api/admin/trains/{id}` - updateTrain()
- `DELETE /api/admin/trains/{id}` - deleteTrain()

**🔹 Member 3 - Schedule Management:**
- `POST /api/admin/schedules` - createSchedule()
- `PUT /api/admin/schedules/{id}` - updateSchedule()
- `DELETE /api/admin/schedules/{id}` - deleteSchedule()

**🔹 Member 4 - Booking & PDF Tickets Management:**
- `GET /api/admin/routes/{id}` - getRoute() *(Route details for booking)*
- `GET /api/admin/schedules` - getAllSchedules() *(Schedule listing for booking)*

**🔹 Member 5 - Station Management:**
- `POST /api/admin/stations` - createStation()
- `PUT /api/admin/stations/{id}` - updateStation()
- `DELETE /api/admin/stations/{id}` - deleteStation()

**🔹 Member 6 - Route Network Management:**
- `POST /api/admin/routes` - createRoute()
- `PUT /api/admin/routes/{id}` - updateRoute()
- `DELETE /api/admin/routes/{id}` - deleteRoute()

**📝 Method Distribution Summary:**
- **Member 1:** 4 methods (data listing for announcements)
- **Member 2:** 4 methods (train CRUD operations)
- **Member 3:** 3 methods (schedule CRUD operations)
- **Member 4:** 2 methods (route/schedule data for booking)
- **Member 5:** 3 methods (station CRUD operations)
- **Member 6:** 3 methods (route CRUD operations)
- **Total:** 19 methods distributed among all 6 members

### Shared Templates:
- `src/main/resources/templates/index.html`
- `src/main/resources/templates/dashboard.html`
- `src/main/resources/templates/fragments.html`
- `src/main/resources/templates/help.html`
- `src/main/resources/templates/debug.html`
- `src/main/resources/templates/admin/dashboard.html` (shared among all admin members)
- `src/main/resources/templates/staff/dashboard.html`

### Static Resources (All Members):
- `src/main/resources/static/css/style.css`
- `src/main/resources/static/js/app.js`
- `src/main/resources/static/images/` (all image files)

### Configuration Files:
- `src/main/resources/application.properties`
- `src/main/resources/application-mysql.properties`
- `pom.xml`

### Documentation Files:
- `README.md`
- `HELP.md`
- `QUICK_START.md`
- `IMPLEMENTATION_SUMMARY.md`
- `BOOKING_ENHANCEMENTS_SUMMARY.md`
- `DYNAMIC_CLASS_PRICING_IMPLEMENTATION.md`
- `TESTING_CHECKLIST.md`
- `VISUAL_GUIDE.md`

---

## **Development Guidelines**

### For Each Team Member:
1. **Focus on your assigned module** - Primary responsibility for your domain
2. **Coordinate with other members** - Some features may require cross-module integration
3. **Follow naming conventions** - Maintain consistency across the project
4. **Test your changes** - Ensure your module works independently and with others
5. **Document your changes** - Update relevant documentation

### Integration Points:
- **User Authentication** integrates with all other modules
- **Booking Management** depends on Train, Schedule, and Station modules
- **Schedule Management** connects Train and Route modules
- **Route Management** connects with Station and Schedule modules

### Admin Development Guidelines:

#### **Admin Controller Structure:**
- **AdminDashboardController.java** contains all admin web interface methods
- **AdminController.java** contains all admin API endpoints
- Each team member is responsible for their specific admin methods in AdminDashboardController

#### **Admin Template Structure:**
- All admin templates are in `src/main/resources/templates/admin/`
- Each member manages their specific admin templates
- `admin/dashboard.html` is shared among all members for overview

#### **Admin Method Naming Convention:**
- **List Methods:** `/admin/{module}` (e.g., `/admin/trains`)
- **Add Methods:** `/admin/{module}/add` (e.g., `/admin/trains/add`)
- **Edit Methods:** `/admin/{module}/edit/{id}` (e.g., `/admin/trains/edit/{id}`)
- **Save Methods:** `/admin/{module}/save` (e.g., `/admin/trains/save`)
- **Delete Methods:** `/admin/{module}/delete/{id}` (e.g., `/admin/trains/delete/{id}`)

#### **Admin Responsibilities by Member:**

1. **Authentication & Announcement Specialist:**
   - User management (CRUD operations)
   - Announcement management (CRUD operations)
   - Admin dashboard overview (shared)

2. **Train Management Specialist:**
   - Train CRUD operations
   - Train class management
   - Train status management

3. **Schedule Management Specialist:**
   - Schedule CRUD operations
   - Daily schedule creation
   - Schedule pricing management
   - Schedule status updates

4. **Booking & PDF Specialist:**
   - Booking management (view, edit, create, cancel, delete)
   - Booking search functionality
   - Passenger management for bookings
   - Test booking creation

5. **Station Management Specialist:**
   - Station CRUD operations
   - Station facility management
   - Station archiving

6. **Route Network Specialist:**
   - Route CRUD operations
   - Route path management
   - Station sequence management

### File Naming Convention:
- Controllers: `[Module]Controller.java`
- Services: `[Module]Service.java`
- Repositories: `[Module]Repository.java`
- Models: `[EntityName].java`
- Templates: `[feature].html` or `admin/[feature].html`

---

## **Getting Started**

1. Each member should clone the repository
2. Set up their development environment
3. Focus on their assigned module files
4. Coordinate with team members for integration
5. Test thoroughly before merging changes

---

*This distribution ensures each team member has clear ownership of their module while maintaining access to shared resources for integration purposes.*
