# UC 1 Add item

## Adding an Item to the inventory

### Navigating to Inventory

 - When a staff member logs in, they are automatically redirected to the Inventory page. If a staff member is not on this page, they can navigate to it by selecting the Inventory option in the header. The Inventory page is where staff can manage items, including adding new ones.
<br>

![Header Navigation to Inventory](https://github.ncsu.edu/engr-csc326-fall2024/csc326-TP-201-1/blob/team/user-guide-screenshots/wolf-cafe-frontend/screenshots/UC1_HEADER.png)

### Select Add Item

- On the Inventory page, staff members can view all current inventory items. If no items are listed, the page will appear empty. Staff can edit existing items by clicking the `Edit` button to modify their name, description, or price. Items can also be deleted by clicking the `Delete` button.

- To add a new item, click the `Add Item` button located at the top of the Inventory page.
<br>

![Select add item button](https://github.ncsu.edu/engr-csc326-fall2024/csc326-TP-201-1/blob/team/user-guide-screenshots/wolf-cafe-frontend/screenshots/UC1_SELECT_ADD.png)

### Submit Item
- After selecting Add Item, a form will appear for adding the new item. Fill in the required fields with valid entries:

    - Name: Cannot be empty.
    - Description: Optional; can be left blank.
    - Price: Must be a positive value.

- Once all fields are filled in, submit the form. The new item will be added, and the system will redirect the user back to the Inventory page.
<br>

![Adding item](https://github.ncsu.edu/engr-csc326-fall2024/csc326-TP-201-1/blob/team/user-guide-screenshots/wolf-cafe-frontend/screenshots/UC1_SAVE_ITEM.png)

### Update Amount
- Back on the Inventory page, the newly added item will appear with a default quantity of 0.<br>

![Non updated amount](https://github.ncsu.edu/engr-csc326-fall2024/csc326-TP-201-1/blob/team/user-guide-screenshots/wolf-cafe-frontend/screenshots/UC1_NO_AMT.png)
- To update the quantity:

    - Click the quantity field for the item and enter a positive integer based on available stock.
    - To save changes, click the Update Inventory button at the bottom of the page.
    - You can update quantities for multiple items before saving. Once saved, a confirmation popup will appear with a success message.
<br>

![Update Amount of Item](https://github.ncsu.edu/engr-csc326-fall2024/csc326-TP-201-1/blob/team/user-guide-screenshots/wolf-cafe-frontend/screenshots/UC1_ADD_AMT.png)
- If successful a popup will appear with the following success message. 
<br>

![Success message for inventory update](https://github.ncsu.edu/engr-csc326-fall2024/csc326-TP-201-1/blob/team/user-guide-screenshots/wolf-cafe-frontend/screenshots/UC1_SUCCESS.png)

### Menu Display
- The menu will now reflect the newly added item. If the item has a sufficient quantity in stock, customers will be able to place orders for it.
<br>

![Customer View](https://github.ncsu.edu/engr-csc326-fall2024/csc326-TP-201-1/blob/team/user-guide-screenshots/wolf-cafe-frontend/screenshots/UC1_CUSTOMER_MENU.png)

# UC 2 Create User

## Registering as Customer (Customer)

A potential **customer** can register themselves as a user in the system. The `Sign Up` button can be clicked to view the registration form page. The fields _Name_, _Username_, _Email_, _Password_, and _Re-enter Password_ can be filled out by the **customer**, before clicking the `Submit` button. A message reading “Registration Successful! You can now log in” will appear, confirming the registration of the **customer** in the system.

![LoginPage-SignUpPointer](https://github.ncsu.edu/engr-csc326-fall2024/csc326-TP-201-1/blob/team/user-guide-screenshots/wolf-cafe-frontend/screenshots/LoginPage-SignUpPointer.png)
![RegisterCustomerPage-SubmitPointer](https://github.ncsu.edu/engr-csc326-fall2024/csc326-TP-201-1/blob/team/user-guide-screenshots/wolf-cafe-frontend/screenshots/RegisterCustomerPage-SubmitPointer.png)

The **customer** is now visible in the `Customer List` table, only viewable by the **admin**.

The **customer** can now log in to the application with the appropriate credentials.


## Adding a Staff Member (Admin)

The **admin** is the only user who is authorized to add new staff members to the system. Assuming the **admin** has logged into the application with the appropriate credentials, they will be automatically directed to the `User` page, which is the default landing page. In the `Staff List` table, the _Admin User_ account is automatically listed, and previously added **staff members** are also visible.

The admin can click the `Add Staff Member` button, to open up the corresponding form page. The fields `Staff Name`, `Username`, `Email`, and `Password`, can be filled out by the admin, before clicking the `Submit` button. A pop-up reading “Staff added successfully!” will appear, confirming the addition of the **staff member** to the system.

![UsersPage-AddStaffPointer](https://github.ncsu.edu/engr-csc326-fall2024/csc326-TP-201-1/blob/team/user-guide-screenshots/wolf-cafe-frontend/screenshots/UsersPage-AddStaffPointer.png)
![AddStaffPage-SubmitPointer](https://github.ncsu.edu/engr-csc326-fall2024/csc326-TP-201-1/blob/team/user-guide-screenshots/wolf-cafe-frontend/screenshots/AddStaffPage-SubmitPointer.png)

The **staff member** is now visible in the `Staff List` table.

The **staff member** can now log in to the application with the appropriate credentials.


# UC 3 Edit User

## Edit Staff/Customers (Admin)

The **admin** is the only user authorized to view and edit **staff members** and **customers**. Assuming the **admin** has logged into the application with the appropriate credentials, they will be automatically directed to the `User` page, which is the default landing page. In the `Customer List` or `Staff List` table, previously registered **customers** and previously added **staff members** are visible.

The **admin** can click the `Edit` button next to the user they wish to edit, opening up the corresponding `Edit Staff/Customer` form page. The fields _Staff/Customer Name_, _Username_, and _Email_ are prefilled with the current entries, and can be replaced with updated information, before clicking the `Submit` button to confirm the edit. A pop-up reading “Staff/Customer updated successfully!” will appear, confirming the update of the user to the system.

![UsersPage-EditPointer](https://github.ncsu.edu/engr-csc326-fall2024/csc326-TP-201-1/blob/team/user-guide-screenshots/wolf-cafe-frontend/screenshots/UsersPage-EditPointer.png)
![EditStaff-SubmitPointer](https://github.ncsu.edu/engr-csc326-fall2024/csc326-TP-201-1/blob/team/user-guide-screenshots/wolf-cafe-frontend/screenshots/EditStaff-SubmitPointer.png)

The changes to the user are now reflected in the respective entry of the respective table in the `Users` page.


# UC 4 Delete User

## Deleting Staff/Customers (Admin)

The **admin** is the only user authorized to view and delete users. Assuming the **admin** has logged into the application with the appropriate credentials, they will be automatically directed to the `User` page, which is the default landing page. In the `Customer List` or `Staff List` table, previously registered **customers** and previously added **staff members** are visible.

The **admin** can click the `Delete` button next to the user they wish to delete. A pop-up reading “User deleted successfully!” will appear, confirming the deletion of the user from the system.

![UsersPage-DeletePointer](https://github.ncsu.edu/engr-csc326-fall2024/csc326-TP-201-1/blob/team/user-guide-screenshots/wolf-cafe-frontend/screenshots/UsersPage-DeletePointer.png)

The change to the respective table is now reflected in the `Users` page.

# UC5 Customer Place Order
After a customer has logged in, they are sent to the Menu. Customers can place orders through this menu and the items they select are added to their carts. Customers can modify their cart by selecting the plus or minus buttons located next to the items in their cart. Customers can optionally provide a tip which is added to their total. Once the customer selects Place Order, their order is sent to the staff members for further processing. 

![Customer Place Order Menu](https://github.ncsu.edu/engr-csc326-fall2024/csc326-TP-201-1/blob/main/wolf-cafe-frontend/screenshots/CustomerPlaceOrder-1.png)
Customer has logged in and is sent to the Menu page.

![Customer Place Order Selecting Items](https://github.ncsu.edu/engr-csc326-fall2024/csc326-TP-201-1/blob/main/wolf-cafe-frontend/screenshots/CustomerPlaceOrder-2.png)
Customers can select items from the menu and they are added to the customer’s cart. In this example, the customer selected the Cheeseburger item twice and the Pepperoni Pizza item twice.
 
![Customer Selecting Minus Button in Their Cart](https://github.ncsu.edu/engr-csc326-fall2024/csc326-TP-201-1/blob/main/wolf-cafe-frontend/screenshots/CustomerPlaceOrder-3.png)
Customers can optionally use the plus or minus symbols in their cart to add or remove items from their cart. 

![Customer Selects 20% Tip](https://github.ncsu.edu/engr-csc326-fall2024/csc326-TP-201-1/blob/main/wolf-cafe-frontend/screenshots/CustomerPlaceOrder-4.png)
The customer can then optionally select a tip. In this example, the customer selects a 20% tip which is added to their total. 

![Customer Successfuly Places Order](https://github.ncsu.edu/engr-csc326-fall2024/csc326-TP-201-1/blob/main/wolf-cafe-frontend/screenshots/CustomerPlaceOrder-5.png)
The customer then selects the button “Place Order” which will place the customers order and a success message will appear. 


# UC6 Fulfill Order

## Fulfilling a Placed Order

### Naviate to Orders Page
- A staff member will be redirected to the inventory page when they log in. To navigate to the orders page select the orders option in the header. 
<br>

![Orders Header](https://github.ncsu.edu/engr-csc326-fall2024/csc326-TP-201-1/blob/team/user-guide-screenshots/wolf-cafe-frontend/screenshots/UC6_Header.png)

### Select Orders to Fulfill
- The orders page will display all non picked up orders in the system and their status. Any order with the placed status can be fulfilled by staff. 
<br>

![Orders Page](https://github.ncsu.edu/engr-csc326-fall2024/csc326-TP-201-1/blob/team/user-guide-screenshots/wolf-cafe-frontend/screenshots/UC6_SELECT.png)

- The staff memeber can click the fulfill button next to an order to mark it for fulfillment. The staff memeber must select the save changes button to confirm all status changes. If the staff wishes to undo a change for saving they can select the undo button next to the order
<br>

![Select Fulfill](https://github.ncsu.edu/engr-csc326-fall2024/csc326-TP-201-1/blob/team/user-guide-screenshots/wolf-cafe-frontend/screenshots/UC6_SAVE.png)

- The page should be updated with the new status changes. 
<br>

![Saved Orders](https://github.ncsu.edu/engr-csc326-fall2024/csc326-TP-201-1/blob/team/user-guide-screenshots/wolf-cafe-frontend/screenshots/UC6_SAVED.png)

### Customer Order View

- The customers order page will now be updated with the new status letting them know to come pickup thier order. 
<br> 

![Customer Orders Fulfilled](https://github.ncsu.edu/engr-csc326-fall2024/csc326-TP-201-1/blob/team/user-guide-screenshots/wolf-cafe-frontend/screenshots/UC6_CUSTOMER.png)


# UC 7 Pickup Order

## Change Status of Order to PickedUp (Staff)

A **staff member** is the only user authorized to change the status of an order to PICKED UP. Assuming a **staff member** has logged into the application with the appropriate credentials, they can navigate to the `Orders` page.

![UsersPage-OrdersPointer](https://github.ncsu.edu/engr-csc326-fall2024/csc326-TP-201-1/blob/team/user-guide-screenshots/wolf-cafe-frontend/screenshots/UsersPage-OrdersPointer.png)

A list of orders is visible, with possible statuses of PLACED or FULFILLED. The **staff member** can click the button `Mark Picked Up` next to any order with a current status of FULFILLED.

![OrdersPage-PickedUpPointer](https://github.ncsu.edu/engr-csc326-fall2024/csc326-TP-201-1/blob/team/user-guide-screenshots/wolf-cafe-frontend/screenshots/OrdersPage-PickedUpPointer.png)

The **staff member** can click the `Save Changes` button to confirm the status update. The order is now marked with a status of PICKED UP.

![OrderPage-SaveChangesPointer](https://github.ncsu.edu/engr-csc326-fall2024/csc326-TP-201-1/blob/team/user-guide-screenshots/wolf-cafe-frontend/screenshots/OrderPage-SaveChangesPointer.png)

The order is now visible in the `Order History` page.


# UC 8 Set Tax Rate

## Update Current Tax Rate (Admin)

The **admin** is the only user authorized to view and edit the application’s current tax rate. Assuming the admin has logged into the application with the appropriate credentials, they can navigate to the `Tax Rate` page. The current tax rate is visible.

![UsersPage-TaxRatePointer](https://github.ncsu.edu/engr-csc326-fall2024/csc326-TP-201-1/blob/team/user-guide-screenshots/wolf-cafe-frontend/screenshots/UsersPage-TaxRatePointer.png)

The **admin** can replace the current tax rate with the updated tax rate, before clicking the `Submit` button to confirm the update. A pop-up reading "Tax rate updated successfully!” will appear, confirming the update of the tax rate to the system.

![TaxRatePage-SubmitPointer](https://github.ncsu.edu/engr-csc326-fall2024/csc326-TP-201-1/blob/team/user-guide-screenshots/wolf-cafe-frontend/screenshots/TaxRatePage-SubmitPointer.png)

The change is reflected in total price calculations for future orders.

# UC9 View Order History
Orders that have been previously fulfilled and picked up by customers will appear in the Order History page for staff members. Staff members can view all of the orders that have been placed in the past and see the total revenue from those orders. Staff members can also optionally filter by a specific item name to only see orders that have been fulfilled and picked up with that item name in them. 

![View Order History Navigation Bar](https://github.ncsu.edu/engr-csc326-fall2024/csc326-TP-201-1/blob/main/wolf-cafe-frontend/screenshots/ViewOrderHistory-0.png)
Staff member is logged in and selects the Order History button in the navigation bar.


![View Order History](https://github.ncsu.edu/engr-csc326-fall2024/csc326-TP-201-1/blob/main/wolf-cafe-frontend/screenshots/ViewOrderHistory-1.png)
Staff member can view the Order History and see the total revenue from all items sold and other relevant information about the orders.

![Filter By Cheeseburger](https://github.ncsu.edu/engr-csc326-fall2024/csc326-TP-201-1/blob/main/wolf-cafe-frontend/screenshots/ViewOrderHistory-2.png)
Staff members can optionally filter by certain items, in this example, the staff member filters by a Cheeseburger. The staff member can then see the revenue from all purchases that included a Cheeseburger. 