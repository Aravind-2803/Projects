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

## 💾 Database

- SmartCEG uses SQLite as its database system.

- The Database module contains the database-management implementation, including:

- databasemanager.cpp
- databasemanager.h
- Qt SQL integration
- SQLite database connectivity

- The repository's database documentation also identifies SQLite as the database used by the project.

---

## 🖥️ User Interface

- The application uses the Qt Framework to create its graphical user interface.

- Qt Designer .ui files are used for designing the different application windows, while C++ source and header files implement their functionality.

- The Login Window, for example, contains:

- logindialog.cpp
- logindialog.h
- logindialog.ui

---

### 📦 Installation & Setup
# Prerequisites

- Make sure the following are installed:

- Qt
- Qt Creator
- C++ Compiler
- SQLite / Qt SQL module
- Steps
- Clone the repository:
- git clone https://github.com/Aravind-2803/SmartCEG.git
- Open Qt Creator.
- Open the project file:
- CEG_SQUARE.pro
- Configure the appropriate C++ kit/compiler.
- Build the project.
- Run the application.

---

### 📸 Application Modules

- The project is divided into the following major components:

- Login Window – Handles user authentication.
- Main Window – Provides the primary application interface.
- Student Window – Provides student-side food ordering functionality.
- Vendor Window – Provides vendor-side food and order management.
- Database – Handles persistent application data.

---

### 🎯 Objectives

- The main objectives of SmartCEG are:

- To digitize the college canteen ordering process.
- To reduce manual food-ordering procedures.
- To provide a convenient ordering interface for students.
- To help vendors manage food items and orders efficiently.
- To maintain application data using a structured database.
- To demonstrate practical implementation of C++, Qt, GUI development, and database connectivity.

---

### 🔮 Future Enhancements

- Possible future improvements include:

- Online payment integration
- Order tracking
- Order history
- Push notifications
- QR-code based ordering
- Real-time order status
- Multiple canteen support
- Admin dashboard
- Sales and order analytics
- Cloud database integration
- Mobile application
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
```
---

## ⚙️Work Flow
```
              ┌─────────────────┐
              │    SmartCEG      │
              │   Login Window   │
              └────────┬────────┘
                       │
             ┌─────────┴─────────┐
             │                   │
       Student Login        Vendor Login
             │                   │
             ▼                   ▼
      Student Window       Vendor Window
             │                   │
             │                   │
             └─────────┬─────────┘
                       │
                       ▼
                SQLite Database

```
---

## 👨‍💻 Developer

**Aravind**
- GitHub: [Aravind-2803](https://github.com/Aravind-2803/Laundry-Management-System)
- Email : aravindv2803@gmail.com

**Shesha**
- GitHub:
- Email : 

**Vetri Selvan**
- GitHub: 
- Email :
---

## 🙏 Acknowledgments

- Built with ❤️ using C++.
- Icons and emojis for visual indicators.
- Inspired by real-world tournament management workflows.

---

<p align="center"> 
  <b>⭐ If you found this project helpful, please give it a star! ⭐</b> 
</p> 
