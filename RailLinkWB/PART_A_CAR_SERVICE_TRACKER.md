# Part A – Mapping EER to Relational Schema

## Car Service & Maintenance Tracker - Database Design

**Student:** IT2140 – Database Design & Development (Part 02)  
**Institution:** SLIIT

---

## EER Overview

The Enhanced Entity-Relationship (EER) diagram for the Car Service & Maintenance Tracker system models the core entities and relationships required to manage vehicle maintenance and service operations. The diagram represents users who own cars, mechanics who perform services, service records documenting maintenance activities, and reviews providing feedback on services. The schema captures essential business rules including user-car ownership, mechanic-service assignments, and service-review relationships, ensuring data integrity and supporting comprehensive tracking of vehicle maintenance history.

---

## 1. Entity-to-Relational Schema Conversion

### 1.1 USERS Table

```sql
CREATE TABLE users (
    user_id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE,
    phone VARCHAR(20) NOT NULL,
    password VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    CONSTRAINT pk_users PRIMARY KEY (user_id),
    CONSTRAINT uq_users_email UNIQUE (email),
    CONSTRAINT chk_users_phone CHECK (phone REGEXP '^[0-9+\\-() ]+$')
);
```

**Mapping Explanation:**
- **Entity Type:** Users entity from EER diagram
- **Primary Key:** `user_id` (auto-generated surrogate key for unique identification)
- **Unique Constraint:** `email` must be unique to prevent duplicate user accounts
- **Not Null Constraints:** Essential fields like name, email, phone, and password cannot be null
- **Check Constraint:** `phone` validates phone number format
- **Timestamp:** `created_at` tracks user registration date

---

### 1.2 CARS Table

```sql
CREATE TABLE cars (
    car_id BIGINT PRIMARY KEY AUTO_INCREMENT,
    model VARCHAR(255) NOT NULL,
    year INTEGER NOT NULL,
    registration_number VARCHAR(50) NOT NULL UNIQUE,
    vin VARCHAR(17) UNIQUE,
    color VARCHAR(50),
    mileage INTEGER DEFAULT 0,
    user_id BIGINT NOT NULL,
    
    CONSTRAINT pk_cars PRIMARY KEY (car_id),
    CONSTRAINT fk_cars_user FOREIGN KEY (user_id) REFERENCES users(user_id) 
        ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT uq_cars_registration UNIQUE (registration_number),
    CONSTRAINT uq_cars_vin UNIQUE (vin),
    CONSTRAINT chk_cars_year CHECK (year >= 1900 AND year <= YEAR(CURDATE()) + 1),
    CONSTRAINT chk_cars_mileage CHECK (mileage >= 0)
);
```

**Mapping Explanation:**
- **Entity Type:** Cars entity from EER diagram
- **Primary Key:** `car_id` (surrogate key)
- **Foreign Key:** `user_id` references users table (1:N relationship - one user can own multiple cars)
- **Unique Constraints:** 
  - `registration_number` ensures each car has a unique license plate
  - `vin` (Vehicle Identification Number) provides additional unique identification
- **Check Constraints:**
  - `year` must be between 1900 and current year + 1
  - `mileage` must be non-negative
- **Referential Integrity:** CASCADE ensures when a user is deleted, their cars are also removed

---

### 1.3 MECHANICS Table

```sql
CREATE TABLE mechanics (
    mech_id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(255) NOT NULL,
    specialization VARCHAR(255) NOT NULL,
    phone VARCHAR(20) NOT NULL,
    email VARCHAR(255) UNIQUE,
    hourly_rate DECIMAL(10,2),
    certification VARCHAR(500),
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    
    CONSTRAINT pk_mechanics PRIMARY KEY (mech_id),
    CONSTRAINT uq_mechanics_email UNIQUE (email),
    CONSTRAINT chk_mechanics_hourly_rate CHECK (hourly_rate >= 0)
);
```

**Mapping Explanation:**
- **Entity Type:** Mechanics entity from EER diagram
- **Primary Key:** `mech_id` (surrogate key)
- **Unique Constraint:** `email` ensures unique mechanic identification
- **Attributes:**
  - `specialization` stores mechanic's area of expertise (engine, electrical, body work, etc.)
  - `hourly_rate` stores billing rate with 2 decimal precision
  - `certification` stores professional qualifications
  - `is_active` is a flag to track currently employed mechanics
- **Check Constraint:** `hourly_rate` must be non-negative

---

### 1.4 SERVICE_RECORDS Table

```sql
CREATE TABLE service_records (
    service_id BIGINT PRIMARY KEY AUTO_INCREMENT,
    service_date DATE NOT NULL,
    service_type VARCHAR(100) NOT NULL,
    description TEXT,
    cost DECIMAL(10,2) NOT NULL,
    status VARCHAR(50) NOT NULL DEFAULT 'PENDING',
    car_id BIGINT NOT NULL,
    mech_id BIGINT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    CONSTRAINT pk_service_records PRIMARY KEY (service_id),
    CONSTRAINT fk_service_car FOREIGN KEY (car_id) REFERENCES cars(car_id) 
        ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT fk_service_mechanic FOREIGN KEY (mech_id) REFERENCES mechanics(mech_id) 
        ON DELETE RESTRICT ON UPDATE CASCADE,
    CONSTRAINT chk_service_cost CHECK (cost >= 0),
    CONSTRAINT chk_service_status CHECK (status IN ('PENDING', 'IN_PROGRESS', 'COMPLETED', 'CANCELLED'))
);
```

**Mapping Explanation:**
- **Entity Type:** ServiceRecords entity from EER diagram (associative entity)
- **Primary Key:** `service_id` (surrogate key)
- **Foreign Keys:**
  - `car_id` references cars table (N:1 relationship - multiple services per car)
  - `mech_id` references mechanics table (N:1 relationship - multiple services per mechanic)
- **Relationship:** This table represents the M:N relationship between Cars and Mechanics
- **Check Constraints:**
  - `cost` must be non-negative
  - `status` must be one of the valid service statuses
- **Referential Integrity:**
  - CASCADE on car deletion (remove service history if car is deleted)
  - RESTRICT on mechanic deletion (prevent deletion if mechanic has service records)
- **Attributes:**
  - `service_type` categorizes the service (oil change, brake repair, inspection, etc.)
  - `description` provides detailed notes about the service performed

---

### 1.5 REVIEWS Table

```sql
CREATE TABLE reviews (
    review_id BIGINT PRIMARY KEY AUTO_INCREMENT,
    rating INTEGER NOT NULL,
    comments TEXT,
    review_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    user_id BIGINT NOT NULL,
    service_id BIGINT NOT NULL,
    
    CONSTRAINT pk_reviews PRIMARY KEY (review_id),
    CONSTRAINT fk_review_user FOREIGN KEY (user_id) REFERENCES users(user_id) 
        ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT fk_review_service FOREIGN KEY (service_id) REFERENCES service_records(service_id) 
        ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT uq_reviews_user_service UNIQUE (user_id, service_id),
    CONSTRAINT chk_reviews_rating CHECK (rating >= 1 AND rating <= 5)
);
```

**Mapping Explanation:**
- **Entity Type:** Reviews entity from EER diagram
- **Primary Key:** `review_id` (surrogate key)
- **Foreign Keys:**
  - `user_id` references users table (N:1 relationship)
  - `service_id` references service_records table (1:1 relationship - one review per service)
- **Unique Constraint:** `(user_id, service_id)` composite unique key ensures one review per user per service
- **Check Constraint:** `rating` must be between 1 and 5 (inclusive)
- **Referential Integrity:** CASCADE ensures reviews are deleted if user or service is removed

---

## 2. Relational Schema Summary

### Complete Schema Listing

1. **USERS** (<u>user_id</u>, name, email, phone, password, created_at)
   - **PK:** user_id
   - **Unique:** email

2. **CARS** (<u>car_id</u>, model, year, registration_number, vin, color, mileage, *user_id*)
   - **PK:** car_id
   - **FK:** user_id → USERS(user_id)
   - **Unique:** registration_number, vin

3. **MECHANICS** (<u>mech_id</u>, name, specialization, phone, email, hourly_rate, certification, is_active)
   - **PK:** mech_id
   - **Unique:** email

4. **SERVICE_RECORDS** (<u>service_id</u>, service_date, service_type, description, cost, status, *car_id*, *mech_id*, created_at)
   - **PK:** service_id
   - **FK:** car_id → CARS(car_id)
   - **FK:** mech_id → MECHANICS(mech_id)

5. **REVIEWS** (<u>review_id</u>, rating, comments, review_date, *user_id*, *service_id*)
   - **PK:** review_id
   - **FK:** user_id → USERS(user_id)
   - **FK:** service_id → SERVICE_RECORDS(service_id)
   - **Unique:** (user_id, service_id)

**Notation:**
- <u>Underlined</u> = Primary Key
- *Italicized* = Foreign Key

---

## 3. Entity Attributes Table

| **Entity** | **Attributes** |
|------------|----------------|
| **Users** | user_id (PK), name, email (UNIQUE), phone, password, created_at |
| **Cars** | car_id (PK), model, year, registration_number (UNIQUE), vin (UNIQUE), color, mileage, user_id (FK) |
| **Mechanics** | mech_id (PK), name, specialization, phone, email (UNIQUE), hourly_rate, certification, is_active |
| **Service Records** | service_id (PK), service_date, service_type, description, cost, status, car_id (FK), mech_id (FK), created_at |
| **Reviews** | review_id (PK), rating, comments, review_date, user_id (FK), service_id (FK) |

---

## 4. ISA Mapping Explanation

### Specialization/Generalization Hierarchy (Optional Extension)

If the system includes user role specialization (e.g., Admin and Customer as subclasses of User), the ISA relationship can be mapped using one of three approaches:

#### **Approach 1: Single Table with Discriminator (Chosen)**

```sql
CREATE TABLE users (
    user_id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE,
    phone VARCHAR(20) NOT NULL,
    password VARCHAR(255) NOT NULL,
    user_type VARCHAR(20) NOT NULL CHECK (user_type IN ('CUSTOMER', 'ADMIN')),
    -- Admin-specific attributes
    admin_level VARCHAR(20),
    -- Customer-specific attributes  
    loyalty_points INTEGER DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    CONSTRAINT pk_users PRIMARY KEY (user_id),
    CONSTRAINT chk_users_type CHECK (user_type IN ('CUSTOMER', 'ADMIN'))
);
```

**Justification:**
- **Disjoint Constraint:** A user can be either CUSTOMER or ADMIN, not both
- **Discriminator:** `user_type` attribute distinguishes between subclasses
- **Advantages:** Simple queries, minimal joins, good for small number of subclass-specific attributes
- **Trade-off:** Some null values for subclass-specific attributes (admin_level null for customers)

#### **Alternative Approach 2: Class-Table Inheritance (Not Used)**

Create separate tables for Admin and Customer, each referencing the base Users table. This approach minimizes null values but requires joins for queries.

#### **Alternative Approach 3: Concrete Table Inheritance (Not Used)**

Create completely separate Admin and Customer tables with duplicated common attributes. This avoids joins but creates redundancy.

**Conclusion:** For this system, Approach 1 (single table) is optimal given the minimal subclass-specific attributes and query simplicity requirements.

---

## 5. Relationship Mapping

### 5.1 User-Car Relationship (1:N)

- **Type:** One-to-Many
- **Implementation:** Foreign key `user_id` in CARS table
- **Cardinality:** One user can own multiple cars; each car belongs to exactly one user
- **Referential Integrity:** CASCADE delete ensures orphaned cars are removed

### 5.2 Car-ServiceRecord-Mechanic Relationship (M:N)

- **Type:** Many-to-Many (ternary relationship)
- **Implementation:** SERVICE_RECORDS table serves as associative entity
- **Cardinality:** 
  - One car can have many service records
  - One mechanic can perform many services
  - Each service record links one car to one mechanic
- **Attributes:** Service-specific attributes (cost, date, type) stored in SERVICE_RECORDS

### 5.3 User-Review-ServiceRecord Relationship

- **Type:** Many-to-Many with constraint
- **Implementation:** REVIEWS table with composite unique constraint
- **Cardinality:**
  - One user can write multiple reviews
  - One service can have one review (from the car owner)
- **Constraint:** UNIQUE (user_id, service_id) prevents duplicate reviews

---

## 6. Refinement and Normalization

### 6.1 Normalization Analysis

The relational schema has been refined to **Third Normal Form (3NF)** to eliminate data redundancy and prevent update, insert, and delete anomalies.

#### **First Normal Form (1NF) Compliance:**
✓ All attributes contain atomic values  
✓ No repeating groups or multi-valued attributes  
✓ Each table has a primary key  

**Example:** Car attributes (model, year, registration_number) are atomic; no arrays or nested structures.

#### **Second Normal Form (2NF) Compliance:**
✓ All non-key attributes are fully functionally dependent on the entire primary key  
✓ No partial dependencies exist  

**Example:** In SERVICE_RECORDS, attributes like `cost`, `service_date`, and `description` depend on the entire `service_id`, not on partial keys.

#### **Third Normal Form (3NF) Compliance:**
✓ No transitive dependencies exist  
✓ All non-key attributes depend directly on the primary key  

**Example:** Mechanic information (name, specialization) is stored in MECHANICS table, not duplicated in SERVICE_RECORDS. Only `mech_id` (FK) is stored in SERVICE_RECORDS, eliminating transitive dependency.

### 6.2 Anomaly Prevention

**Update Anomaly Prevention:**
- Mechanic details are stored once in MECHANICS table
- Updating a mechanic's specialization requires changing only one row
- Example: If mechanic's hourly rate changes, update occurs in MECHANICS table only

**Insert Anomaly Prevention:**
- New mechanics can be added without requiring an existing service record
- New cars can be registered without immediate service history

**Delete Anomaly Prevention:**
- Deleting a service record doesn't remove mechanic information
- Historical data preserved through appropriate CASCADE/RESTRICT constraints
- Soft delete implemented via `is_active` flag in MECHANICS table

### 6.3 Design Decisions

1. **Surrogate Keys:** Auto-incrementing IDs used for all primary keys to ensure uniqueness and improve join performance

2. **Cascade Rules:**
   - User deletion → CASCADE to cars and reviews (removes all owned data)
   - Car deletion → CASCADE to service records (removes maintenance history)
   - Mechanic deletion → RESTRICT if service records exist (preserves historical data)

3. **Composite Unique Constraints:**
   - (user_id, service_id) in REVIEWS ensures one review per service per user

4. **Check Constraints:**
   - Rating limited to 1-5 range
   - Cost and mileage must be non-negative
   - Year validated against reasonable range
   - Status fields restricted to valid enum values

5. **Data Integrity:**
   - NOT NULL constraints on essential fields
   - UNIQUE constraints on email addresses and registration numbers
   - DEFAULT values for timestamps and boolean flags

---

## 7. Conclusion

The relational schema for the Car Service & Maintenance Tracker system has been systematically derived from the EER diagram following proper mapping rules. The schema is normalized to 3NF, ensuring data integrity, minimizing redundancy, and preventing common database anomalies. All entity types, relationships, and constraints have been accurately represented through appropriate use of primary keys, foreign keys, unique constraints, and check constraints. The design supports efficient querying while maintaining referential integrity across all related entities.

---

**End of Part A**





