# Restaurant Management System
## Programmer Manual

**CSC 478 Capstone Project**
**Date:** 4/29/2026

---

### Table of Contents
1. Introduction
2. System Overview
3. Project Structure
4. Coding Conventions
5. Backend Logic (backend)
6. Frontend Logic (UI)
7. System Flow
8. Running the Project
9. Test Plan and Test Results
10. Known Bugs and Issues

---

## 1. Introduction

This Programmer Manual provides technical documentation for developers working on the Restaurant Management System (RMS).
It explains the system architecture, code structure, database integration, and how different components interact. It also includes a list of known bugs that may be encountered.

---

## 2. System Overview

The RMS is a desktop-based kiosk system developed using:

- Python 3.12
- PyQt (GUI Framework)
- MySQL (Database)

In a restaurant setting, there are multiple different types of employees:

- Host
- Waiter
- Chef
- Manager
- Owner

Each of these employees have different sets of responsibilities, some of which overlap with each other.
With RMS, each responsibility an employee might have is placed in its own tab at the top of the screen.
Depending on the role of each employee, they will have access to one or more of these tabs:

- seatingTab (seating customers)
- orderingTab (taking orders from customers)
- foodPrepTab (keeping track of which orders have been completed)
- salesTab (viewing sales data from past tickets)
- payTab (taking payment from customers)
- staffingTab (adding and removing employees from the system)
- menuTab (for editing items on the menu)

Each tab is its own file, located in `RestaurantManagementSoftware/ui`. The tab will load a Qt Creator
ui layout file (`.ui`) which are all located in `widgets/`.

In `RestaurantManagementSoftware/backend`, each ui tab has its corresponding "manager" for handling requests to the
MySQL server, which coordinates data between users and keeps track of data, like customer orders (tickets).

We also have testing infrastructure in `RestaurantManagementSoftware/tests`, which validate that everything is working
before we release RMS.

---

## 3. Project Structure

The project is organized as follows:

- `RMS`: The main code folder
    - `ui`: The user interface code
    - `backend`: The backend interface logic
    - `tests`: Code for testing
- `widgets`: The QtCreator UI files
- `docs`: Project and user documentation
- `nixScripts`/`winScripts`: utility scripts for the program
- `venv`: virtual python environment - generated from `init.sh`/`init.bat`

---

## 4. Coding Conventions

In order to keep a clean project that we can all work on without issues, We use the following coding conventions:

- All indentations MUST be 4 spaces. Python throws a fit if tabs and spaces are mixed.
- When importing multiple classes, put the classes in parentheses and have each one on its own line and indented. For example:

```
from Package.SubPackage import (
    Class1,
    Class2,
)
```

- All variable names are `snake_case`.
- All function names are `camelCase`.
- All class names are `PascalCase`.
- All constants are `ALL_CAPS_SNAKE_CASE` and must be `Final[type]`.
- All classes should have one blank line below the `class ClassName():`.
- All functions should have at least two blank lines beneath to visually separate functions from each other.
- If there are multiple classes in a file, or global functions in the file with classes, they should have three blank lines between them.
- Function comments are placed at the top inside the function with `''' docstring comments '''`.

If you are confused about something, try looking at other files in the project or ask Ian. The conventions will be added to the documentation.

---

## 5. Backend Logic

Sections:
5.1: Chef
5.2: Seating Manager
5.3: Login Manager
5.4: Maintenance Manager
5.5: Manager
5.6: Menu
5.7: Sales Manager
5.8: Server Interface
5.9: Staffing Manager
5.10: Ticket
5.11: Order Manager


5.1 Chef:
    The Chef class's goal is to handle tickets

    It contains three methods:

    1. getOrders
       updates the local list of orders to sync up with the database

    2. changeStatus:
        Updates the status of a ticket depending on how close it is to completion

    3. changePriority:
       Updates the status value of a ticket, the higher the number, the higher the priority

5.2 Seating Manager:
    Handles customer seating and manages table statuses.

    It contains six methods:

    1. assignTable: Takes a valid table id and customer, and updates the database to reflect the customer being at that table and sets the server as the user who initially entered it into the database. Can be changed later to another user.

    2. unassignTable: Takes a valid table id and returns the names of the customers, if any, that are at the inputted table.

    3. getSeatingTables: Returns data about the seating tables.

    4. getEmployeeRoles: This method returns a list of employees and their respective roles.

    5.getAssignableEmployees: returns a list of employees that the currently logged in user can assign to a table.

    6. canUserAssignTables: checks if the current user can assign tables, returns true if they can, otherwise false
    7. validateTable: returns true if a table is in the database, false if it isn't.

5.3 Login Manager

    This class is responsible for handling user logins. References the Database for hashvalues, and stores the user's name and role to be called throughout the
    program

5.4 Maintenance Manager

    The maintenance manager has been removed and all its functionality is in maintenanceTab.

5.5 Manager
    The manager class handles the hiring / firing of employees that are their subordinates. They can also update the menu. This class contains 5 methods:

    1. checkValidEmployee: Verifies if an employee is actually in the database, used before other queries to prevent errors.

    2. Assign: Assigns a server to a table.

    3. modifyPrice: Takes the name of a menu item and the new price of it. It first ensures the item is in the database, if it is the price is then updated.

    4. addMenuItem: Takes an inputted item name and price and adds it to the database.

    5. removeMenuItem: Takes an inputted menu item name, checks if it is a valid menu item, then removes it.

5.6 Menu
    Menu handles food data. It has two methods:

    1. getFoodData: This method updates the class's list of menu items with the database's.

    2. getPrice: queries and returns the price of a given menu item from the database.

5.7 Sales Manager
    Generates sales data from past tickets for the owner

    1. getSalesData: This method takes a start date and an end date and returns statistics for each item based on its price and how much it was ordered between the given dates.

    2. ShowIncome: This method takes a start date and end date, then totals the price of all tickets between the times and returns it.

5.8 Server Interface:
    Serves as an important foundation for the other classes to run. It allows the code to connect to the SQL database.
    It has five methods:

    1. queryPrepared: This method takes a string that contains an sql statement and a tuple. It sends a request to the database based on these two pieces of information and returns the result.

    2. query: functions the same as query prepared, but does not have the tuple. It simply takes a string containing an sql function, and returns the resulting value from the database.

    3. isConnected: Returns true if the program is connected to the database.

    4. login: Takes a username and password, logs the user in, then checks their permission, and throws an error if access is denied, if the database does not exist, or if an unknown error occurred.

    5. logout: closes the connection between the code and the database.

    6. getQueryStatus: returns a string of the status of the previous query

5.9 Staffing Manager: The staffing manager handles the adding, removing, and updating of staff in the database. It has four methods:

    1. ListStaff: returns all the staff Names, roles, shift, and usernames.

    2. addStaff: Takes all the information about a new employee as well as a password, It then encrypts the password then passes all the information into the database.

    3. RemoveStaff: takes the name of a staff member and deletes them from the database.

    4. updateStaff: Takes the name of a staff member, a new role and shift. It then changes the employee's information in the database to reflect the new role and shift.

5.10 Ticket: This method handles creation, modification, and removal of tickets in the database. This class has the following methods:

    1. getTicketID: This method takes a ticket and returns its ID.

    2. setTicketID: This method takes a ticket and an ID and sets the tickets ID to be the inputted ID.

    3. getOrder: this method takes a ticket and returns its order.

    4. getCustomer: this method takes a ticket and returns its customer.

    5. setMade: This method takes a ticket and sets the items being made.

    6. getTableId: This method takes a ticket and returns the id of the table it is associated with.

    7. getServer: this method takes a ticket and returns the waiter working with it.

    8. addOrder: takes a ticket, an item, a price and adds it to the order on the inputted ticket.

    9. removeItem: takes a ticket and an index. It removes the item at that index on the ticket if the index is valid, otherwise it returns false.

    10. getItemsToMake: Takes a ticket and returns all the items that have been made = "False".

    11. getOrders: takes a ticket and returns its order.

    12. getPriority: takes a ticket and returns its priority.

    13. getStatus: takes a ticket and returns its status.

    14. changePriority: takes a ticket and a priority value and sets the tickets priority to that new value.

    15. changeItemPrice: Takes a ticket, an index, and a price and changes the price at that index on the ticket.

    16. getTotalPrice: takes a ticket and returns that total value of all the items on it.

    17. addServer: takes a ticket and a server id and adds that id to the ticket.

    18. checkoutTicket: Takes a ticket and stores it into past tickets, then removes it from the current tickets.

    19. orderToString: Takes a ticket and returns a string of its information.

    20. stringToOrder: takes a ticket and a string and adds the string to the order.

    21. toString: Takes a ticket and returns a string containing its id.

    22. sendToKitchen: takes a ticket and allows for it to be seen by kitchen Staff.

    This Class also works in tandem with the FoodItem class.
    These objects will contain the information for individual items in the Order / Ticket
    1. Variables: name (str), price (int), order specifications (str), isMade(bool)
    2. Methods: getters and setters for the above variables

5.11 Order Manager

    1. getCurrentTables: returns the tableNumbers of all restaurant tables in the resTable table in the database with the user's name as the waiter.

    2. fetchTickets: returns all tickets in the current ticket table in the database that have the user's name as the server/waiter.

    3. fetchAllFinishedTickets: returns all tickets in the current ticket table in the database marked as finished (status 2).

    4. FetchTicketsViaQuery: takes a query and data and returns a list of tickets that match the query and data.
 ---

## 6. Frontend Logic (UI)

The frontend is built using PyQt.

**Responsibilities:**
- Handle user interaction
- Display menus, tables, and tickets
- Send user input to the backend
- Update UI based on backend responses

**UI Components (widgets/ directory):**

```text
foodPrepTab.ui
- Used by the Chef role
- Displays active orders and allows updating ticket status
- Allows the chef to change the priority of tickets

ask.ui
-establishes a confirmation box for logging out

maintenanceTab.ui
- Used for system maintenance tasks
- Handles administrative operations
- Allows for admins to query the database

menuTab.ui
- Used by the Manager
- Allows adding, editing, and updating menu items
- displays a up to date table of all menu items

orderingTab.ui
- Used by Servers/Waiters
- Handles order creation and item selection
- Displays a list of current tickets and their statuses
- Allows for item price changes and for custom specification messages to be made for each item

payTab.ui
- Handles payment processing and checkout functionality

salesTab.ui
- Used by Managers/Owners
- Displays sales reports and analytics between given dates

seatingTab.ui
- Used by the Host
- Manages table assignments and seating
- Displays tables and the staff currently assigned to them
- Allows for tables to be reassigned and closed

serverSetupTab.ui
- Handles server login and configuration

staffingTab.ui
- Used by Managers
- Manages employee roles and staffing
- allows for staff roles and shifts to be changed
- allows for new worrkers to be added
```

---

## 7. System Flow

1. User interacts with UI
2. UI sends request to backend
3. Backend validates request
4. Backend sends query to MySQL
5. Database returns data
6. Backend processes response
7. UI updates display

---

## 8. Running the Project

To run the system:

1. Ensure Python 3.12 is installed
2. (Windows users only) Open an administrator powershell terminal and run `Set-ExecutionPolicy Unrestricted`.
3. run `bash nixScripts/init.sh` on Linux/macOS or `.\winScripts\init.ps1` on Windows to initialize python.
4. run `bash nixScripts/run.sh` or `.\winScripts\run.sh` to start the program.

In development, we sometimes need to clear out cached data.
You can start with a fresh python environment by running `bash nixScripts/clean.sh` or `.\winScripts\clean.ps1`.
Then run `init` again like mentioned above.

If you want to run a release build, you can run `build`, and it will generate an exe on windows or a .app bundle on mac.
The release build is compiled using pyinstaller. All dependencies should be automatically placed into the exe or bundle.


---

## 9. Test Plan and Test Results

**Test Plan:**
- Verify login functionality for all roles
- Test table assignment and clearing
- Validate order creation and updates
- Ensure database synchronization

**Test Results:**
- Minor bugs identified (see below)

---

## 10. Known Bugs and Issues

- Occasionally, alt+tab will hard crash the program (python interpreter crashes)
- Items can't be removed from the ticket after it's been made
- Update and add employee buttons need to be switched in the UI
- Server login screen needs more polish, it looks like garbo
- Ticket list in ordering tab should display customers' names
- Seating tab cannot be refreshed automatically, dropdowns don't work if it's enabled
- Order tab has comments field as 'Spec' instead of 'Comments'.
