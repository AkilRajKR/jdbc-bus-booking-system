# JDBC Bus Booking System

A console-based Bus Reservation System built using **Core Java** and **JDBC**.  
It allows users to book bus tickets, check seat availability, and manage bookings using a MySQL database.

---

## 🚍 Features

- User can:
  - View available buses
  - Book a ticket
  - Check seat availability
  - Cancel a booking (if implemented)
- Admin/Developer can:
  - Add buses (via DB)
  - Change bus capacity, route, and timings (via DB)
- Persistent storage using **MySQL**
- Clean separation of:
  - Database layer (JDBC)
  - Business logic (Java classes)
  - Model classes (Bus, Booking, Passenger, etc.)

---

## 🛠️ Technologies Used

- **Java SE** (Core Java)
- **JDBC** (Java Database Connectivity)
- **MySQL** (Relational Database)
- **Eclipse IDE**
- **Git & GitHub** for version control

---

## 🗄️ Database Design (example)

**Database:** `busresv` (or your actual DB name)  
**Tables (example):**

1. `bus`
   - `bus_no` (INT, PK)
   - `ac` (BOOLEAN / TINYINT)
   - `capacity` (INT)
  
2. `booking`
   - `passenger_name` (VARCHAR)
   - `bus_no` (INT, FK → bus.bus_no)
   - `travel_date` (DATE)
   

## ⚙️ Setup Instructions

### 1. Clone the repository

```bash
git clone https://github.com/AkilRajKR/jdbc-bus-booking-system.git
cd jdbc-bus-booking-system
