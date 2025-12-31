# 🚌 Bus Reservation System (C Language)

## 📌 Project Overview
This project is a **Bus Reservation System** developed in **C language** as a **First Semester Project**. It is a console-based application that allows administrators to manage bus details and users to sign up, log in, book tickets, and view passenger information. The system uses **file handling** to store and manage persistent data such as buses, users, and tickets.

---

## 🎯 Objectives
- To understand **structured programming** in C  
- To implement **file handling** for data storage  
- To apply **structures and functions** in real-world scenarios  
- To build a basic **menu-driven reservation system**

---

## 🛠️ Technologies Used
- **Programming Language:** C  
- **Compiler:** GCC / Turbo C  
- **Platform:** Windows (uses `windows.h`)  
- **Storage:** Binary files (`.bin`)

---

## 👤 User Roles

### 1. Admin
- Add bus details  
- View bus list  
- Update or delete bus information  
- View and delete passenger records  

### 2. User
- Sign up  
- Log in  
- Book bus tickets  
- View passenger details  

---

## 📂 Data Structures Used

### 1. User Structure
Stores user registration details:
- Full Name  
- Username  
- Password  
- Phone Number  

### 2. Bus Structure
Stores bus-related information:
- Bus Number  
- Source Destination  
- End Destination  
- Total Seats  
- Available Seats  
- Travel Charge  

### 3. Passenger Structure
Stores ticket booking details:
- Passenger Name  
- Passenger ID  
- Age  
- Bus Number  
- Seat Number  
- Source and Destination  

### 4. Admin Structure
Stores admin credentials.

---

## 📁 File Handling
The system uses binary files for data persistence:
- `list.bin` → Stores bus details  
- `tickets.bin` → Stores passenger ticket information  
- `login_up.bin` → Stores user login/signup details  

---

## ⚙️ Main Functionalities

### 🔐 Authentication
- Admin login with predefined credentials  
- User signup and login system  

### 🚌 Bus Management (Admin)
- Add buses to the system  
- View all available buses  
- Delete or update bus records  

### 🎟️ Ticket Booking (User)
- View available buses  
- Book tickets based on source & destination  
- Automatic seat allocation  
- Unique passenger ID generation  

### 📄 Passenger Information
- Display all booked passengers  
- Delete passenger records using passenger ID  

---

## 🎨 Additional Features
- Colored text output for better UI experience  
- Loader animation during login  
- Seat availability tracking  
- Random passenger ID generation  

---

## ▶️ How to Run the Program

### Prerequisites
- C Compiler (GCC recommended)  
- Windows OS (uses `windows.h`)  

### Compile
```bash
gcc bus_reservation.c -o bus_reservation
