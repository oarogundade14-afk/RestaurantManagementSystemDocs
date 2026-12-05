# Restaurant Management System
## Installation & Setup Documentation

---

## 1. Introduction

The **Restaurant Management System (RMS)** is a kiosk-style desktop application designed to support daily restaurant operations through a **role-based access system**.

The system allows:

- Hosts to seat customers
- Waiters to take and modify orders
- Chefs to prepare food
- Managers to manage staff and update menus
- Owners to generate sales reports

All roles connect to a **shared centralized database**, allowing real-time synchronization across multiple machines.

---

## 2. System Architecture Overview

- **Programming Language:** Python 3.12
- **User Interface:** PyQt (Qt GUI framework)
- **Database:** MySQL
- **Database Connectivity:** MySQL Python Connector
- **Application Type:** Kiosk-style desktop application
- **Architecture:** Multi-role, role-based access
- **Runtime Required:** Python 3.12
- **Cross-platform Support:** Windows + macOS + Linux

---

## 3. Prerequisites

Before installing the project, ensure the following are installed:

1. Python 3.12
2. MySQL Server
3. Git

> Note: Required Python dependencies are installed automatically during initialization.

---

## 4. Installation Steps

Follow these steps carefully.

---

### Step 1: Download the Project

Open a terminal or Git Bash and run:

    git clone [REPOSITORY_LINK]
    cd RestaurantManagementSystem

---

### Step 2: Initialize the Project

#### For macOS / Linux

Open Terminal and run:

    bash nixScripts/init.sh

---

#### For Windows

Open PowerShell as Administrator and run:

    Set-ExecutionPolicy Unrestricted
    .\winScripts\init.ps1

---

### Step 3: Set Up MySQL Database

1. Open MySQL (Workbench or terminal)
2. Run:

    CREATE DATABASE restaurantPOSsystem;

3. Confirm the database was created successfully

---

### Step 4: Configure Database Connection

Locate the database configuration file in the project and update:

- Host: localhost
- Username: your MySQL username
- Password: your MySQL password
- Database: restaurantPOSsystem

---

### Step 5: Run the Application

#### For macOS / Linux

    bash nixscripts/run.sh

---

#### For Windows

    .\windscripts\run.ps1

---

### Step 6: Launch the System

- The application will open
- A login screen will appear
- Enter your credentials to begin

---

## 5. Troubleshooting

### Python not recognized
- Make sure Python 3.12 is installed
- Restart your computer

---

### Scripts will not run (Windows)
Run:

    Set-ExecutionPolicy Unrestricted

---

### MySQL connection failed
- Make sure MySQL server is running
- Double check username and password
- Confirm the database exists

---

### Missing dependencies
Run:

    pip install PySide6 mysql-connector-python pyright pyinstaller

---

## 6. Notes

- The system runs locally on each machine
- All machines must connect to the same database for real-time updates
- Windows may require administrator permissions to run scripts

