# Restaurant Management System
## Customer User Manual

Version: 1.0
Last Updated: April 29 2026
Prepared By Ola, Harold, Esther, Charlie, Ruth, Andrew, Greg, Ian;

---

## Table of Contents
1. Introduction
2. Getting Started
3. Starting an Order
4. Browsing the menu
5. Customizing Your Order
6. Payment Process
8. Tracking Order Status and Food Prep
9. Canceling an Order
10. Staffing Tab
11. Menu Tab
12. Sales Reports
13. Seating Tab
14. Accessibility Features
15. Security & Privacy
16. Troubleshooting
17. System Limitations
18. Thank You & Closing Remarks

---

# 1. Introduction

Welcome to the Restaurant Self-Service Kiosk System.

This kiosk allows customers to:
- Check in and request seating
- View the full menu
- Place orders
- Customize food items
- Pay securely
- Leave tips
- Track order status

The system is designed to be simple, fast, and easy to use.

---

# 2. Getting Started


To install your copy of RMS unzip the archive and run INSTALL.bat as administrator. This will:

- Copy the contents to the correct location on your system
- Create a desktop icon that will appear for all Windows users

If you would like to remove the RMS from your system, you can do so by running UNINSTALL.bat as administrator.

---

When you first start the software, you will be prompted to login to the server.

Once the server is logged into, the  login screen will display, prompting users to login.
There will be the following default users/passwords when the program is first setup:

- Admin/6pccmsmcK&c
- Owner/Test
- Host/Test
- Manager/Test
- Chef/Test
- Waiter/Test
- user/password

Once logged in, the screen will display the tabs your roles has access to, which may include:

- Seating
- Ordering
- FoodPrep
- Sales
- Staffing
- Menu
- Payment

There will also be a logout button in the top right corner,

To begin, select the desired tab

---

# 3. Starting an Order

To place an order:
1. Go to the Ordering Tab
2. The tickets will be listed on the left, the items on the ticket in the middle and Menu items on the right
   Note: the ticket list only displays tickets that you have created, you cant see other servers tickets!
3. Enter in the table number and customer name into the appropriate boxes
4. Tap "create ticket"

---

# 4. Browsing the Menu


The menu includes all items such as:

- Appetizers
- Main Courses
- Drinks
- Desserts

To add an item:

1. Select the ticket on the left list
2. Select the menu item on the right list
3. Enter in specifications in the box, including order options!
4. Tap Add to Order

To send the Order to the kitchen,  tap the Order button!

Note!!!!!!: you will not be able to add items to the order until the current order is done!
If a customer wants to order more beforehand, create a new ticket!



You can:
- Add items
- Remove items
- add specifications
- Edit price (if Manager or Owner)

---

# 5. Customizing Items

Certain menu items allow modifications such as:

- No onions
- Extra cheese
- Cooking preference (rare, medium, well-done)
- Add-ons

When adding an item with specification, add the specification in the box to the left of the order button before you click it!

---

# 6. Reviewing Your Order

Select the Payment Tab

Before checkout, you will see an order summary screen.

All tickets with the Order Ready Status (status = 2 ) will be displayed

This screen displays:
- All selected items and specification
- Individual prices
- Subtotal
- Tax
- Total

You may:
- Switch back to Ordering to:
   - Edit items
   - Remove items
   - Continue adding items
- Proceed to payment
- Tap the Pay Button

When the pay button is selected the order is removed from the system and is archived for Sales Data reports, so you can no longer edit the ticket

---

# 7. Payment Process  ------ NOT IMPLEMENTED

To complete your order:

1. Tap **Proceed to Payment**
2. Choose payment method:
   - Credit/Debit Card
   - Mobile Pay (if supported)
   - Gift Card
3. Insert or tap card
4. Confirm payment amount
5. Add tip (optional)

After successful payment:
- A receipt will be displayed
- You may choose printed or digital receipt

---


# 8. Tracking Order Status and Food Prep

The kiosk may display order stages such as:


- Order Received (status = 0)
- Preparing (status = 1)
- Ready (status = 2)
- Order Not Submitted (status = 3)

These will be viewable on the OrderingTab, Pay Tab and Food Prep Tab.
Orders will start with status 3, and move to status 0 when submitted
In the FoodPrep tab, you can press mark complete to change status 0 to 1,
You may also monitor a nearby display screen for your order number.

**Food Prep**
Tickets are ordered by priority, then by the time on the ticket. Tickets with higher priority will be higher on the list, and tickets with the newer times will be lower on it.

You can change the priority of the order with the "move up" and "move down" buttons, which add or subtract 1 from the priority respectively. Select the Ticket then the corresponding button to change the priority

When an order is started, select the ticket then the "mark completed" button to mark the order as in progress. This changes the status from 0 to 1.

When an order is completed, select the ticket then the "mark completed" button to mark the order as ready. This changes the status from 1 to 2.
The ticket will then be viewable in the payment tab.


---

# 9. Canceling an Order

Orders may only be canceled before payment.

After payment:
- Please speak with staff for assistance.

---
# 10. Staff Management

To manage staff accounts, select the staffing tab (only Admins, Owners and Managers can use this tab, but others can view the data)

In this tab you can:
- add an employee
- remove an employee
- change an employee's role

To add an employee:
   - Enter their Name, Username, password and role in to the respective boxes
   - Press the "+" Button below the list of employees
     Note: usernames must be unique and you cannot change passwords once set
To remove an employee:
   - Select the employee from the list of employees
   - Press the "-" Button below the list of employees
To change an employee's role:
   -  Select the employee from the list of employees
   -  Enter their new role in the respective box
   -  Press the update button
---
# 11. Menu


In order to modify the Menu select the Menu Tab (only accessible to Owners, Admins, Managers)

In this tab you can:
-  add an item
-  remove an item
-  change an items price

To add an item to the Menu:
- Enter in the item name, and price in the respective boxes
- press the add item button
To remove an item from the menu:
- Enter in the item Names in the respective box
- press the remove item button
To change an items price
- Enter in the item name, and price in the respective boxes
- press the change price button

---
# 12. Sales Data

To access sales data, go to the sales tab( role must be Admin or Owner)

Authorized users can access sales data by:
- inputting the range of dates they want data from into the corresponding boxes in YYYY-MM-DD format.
- clicking the submit button
Note: the date provided will be exclusive

The total sales amount is listed on the left, and the items sold are listed on the right.

---
# 13. Seating

The seating tab is available to Hosts, Manager, Owner and Admin roles

In this tab Hosts and others can mark tables as occupied and add customers

Managers, Owners and Admins can assign tables to servers in this tab.

The tab contains a list of tables, with the non-occupied ones on the top

To mark a table as occupied:
- select the 'Occupied' option on the left drop down for the corresponding table
- enter in the customers name in the menu that pops up

To mark a table as not occupied:
- select the 'Not Occupied' option on the left drop down for the corresponding table

To assign a server/waiter to a table
- Choose the corresponding table in the drop down at the bottom of the tab
- Enter the server/waiters name in the box below the drop down
- Click the assign server button.


# 14. Accessibility Features

The kiosk includes:

- Large touch buttons
- Simple navigation
- Clear pricing display
- Easy-to-read fonts

If assistance is needed, staff are always available.

---

# 15. Security & Privacy

The kiosk system:

- Encrypts payment information
- Does not store card details locally
- Protects personal information

---

# 16. System Limitations

- Requires active database connection.
- Payment processing depends on external systems.
- Orders cannot be modified after payment without staff assistance.
- The Kiosk may temporarily pause during updates or maintenance.

---
# 17. Troubleshooting

If the kiosk:
- Freezes
- Does not respond to users request appropriately
- Displays an error message

Please notify a member of the RMS team immediately.

---

# 18. Thank You

Thank you for using our Restaurant Kiosk.

We hope your experience is fast, convenient, and enjoyable.

Enjoy your meal!

