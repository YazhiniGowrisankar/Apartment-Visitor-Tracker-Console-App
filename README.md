# 🛂 Apartment Visitor Entry Tracking System

A **Java-based console application** for managing apartment visitor entries, resident approvals, parking allocations, and security monitoring.

---

## 🚀 Key Features

### 🔐 User Accounts & Authentication

* Supports three roles:

  * **Admin**
  * **Resident**
  * **Security**
* Each role has its own dedicated dashboard and permissions.

---

### 🏠 Resident Dashboard

* Pre-register (pre-approve) visitors before arrival.
* Approve or deny incoming visitor access requests.
* View personal visitor logs and visit history.

---

### 🛂 Security Dashboard

* Check-in visitors who have been approved by residents.
* Auto-assign available parking slots.
* Send arrival notifications to residents.
* Check-out visitors and release allocated parking slots.
* Access all visitor entry/exit logs.

---

### 🧑‍💼 Admin Dashboard

* View complete visitor history across all apartments.
* Monitor real-time parking slot availability.
* Generate simple visitor and security audit reports.

---

## 🅿️ Parking Management System

* Maintains **5 parking slots** (`P1` to `P5`).
* Tracks which visitor occupies each slot.
* Automatically assigns slots during check-in.
* Frees slots automatically during check-out.

---

## 🧰 Tech Stack

* **Language:** Java
* **Application Type:** Console Application
* **Data Storage:** In-memory using Java Collections
  (ArrayList, HashMap, etc.)

---

## ▶️ How to Run

1. Ensure **Java (JDK)** is installed on your system.
2. Compile the application:

   ```bash
   javac ApartmentVisitorApp.java
   ```
3. Run the application:

   ```bash
   java ApartmentVisitorApp
   ```

---
