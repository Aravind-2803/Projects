# SmartCEG – CEG Square

## Canteen Management & Food Ordering System

**SmartCEG (CEG Square)** is a desktop-based **Canteen Management and Food Ordering System** developed to simplify food ordering and canteen management within a college campus.

The application provides separate interfaces for **students and vendors**, allowing students to browse food items and place orders while vendors can manage food items and process student orders.

---

## 🚀 Features

### 👨‍🎓 Student Module

- Student login and authentication
- View available food items
- Browse the canteen menu
- Place food orders
- Manage and view orders
- User-friendly graphical interface

### 👨‍🍳 Vendor Module

- Vendor login
- Manage food items
- Add and update menu items
- View incoming student orders
- Manage order status
- Maintain canteen-related information

### 🔐 Login System

- Separate access for students and vendors
- Login validation
- Role-based navigation
- Dedicated interfaces for different users

### 🗄️ Database Management

- SQLite database integration
- Centralized database manager
- Storage of user and application data
- Database operations handled through dedicated C++ classes

---

## 🛠️ Technologies Used

| Technology | Purpose |
| ---------- | ------- |
| **C++** | Core application development |
| **Qt Framework** | GUI development |
| **Qt Designer** | User-interface design |
| **SQLite** | Database management |
| **Qt SQL** | Database connectivity |

---

## 🏗️ Project Structure

```text
SmartCEG/
│
├── Built IN Files/
│   ├── CEG_SQUARE.zip
│   └── Readme.md
│
├── Database/
│   ├── CEG_SQUARE.pro
│   ├── databasemanager.cpp
│   ├── databasemanager.h
│   └── README.md
│
├── Login Window/
│   ├── logindialog.cpp
│   ├── logindialog.h
│   ├── logindialog.ui
│   └── README.md
│
├── Main Window/
│   └── ...
│
├── Student Window./
│   └── ...
│
├── Vendor Window./
│   └── ...
│
├── main.cpp
├── CEG_SQUARE - PROJECT REVIEW.pdf
└── README.md
