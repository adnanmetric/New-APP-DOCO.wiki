# User Access roles
User access roles are an important feature in the Metric app that allows administrators to manage financial accounts. These roles allow administrators to assign different levels of access to different users, to access some specific functionality users do not access all the app data, billing screen to edit some information about the owner. Users can not access sensitive financial information, migrate data and owner profiles, etc

 **Owner access roles**
* The owner should be able to add user access
* The owner should be able to remove users
* The owner will be able to edit the user access (can not edit user info - name and email address ONLY edit the access)

**How to add a user from the app**

1.  From the main screen, Dashboard select the "Menu" tab
2.  From the Top select "Users"
3.  Add user- name, email, and type of user
4.  Select the type of user access role Manager, full access, and view only
5. When the user adds from the email received by the user. Users log in from that email and manage financial accounts.

## Types of user access role <br/>
#### Manager<br>
#### Full access<br>
#### View Only

**Manager Access use cases:**

*  Manager access will further have 3 subsections - Income / Expense / Deposit & Withdrawal
*  The user can multi-select these - meaning they can have access to more than 1 or all 3 (income/expense/withdrawal)
*  They CAN access Add & Save Products
*  The manager Can not access the User access tab and feature
*  The manager can not access the Data migration screen
*  The manager can not access the Billing / Subscription screen
*  Can not access Reports
*  Can not access the dashboard
*  Can not access the profile screen or the edit profile screen (no user should ever be able to access another user's email address as that will be a security breach and since the child user shouldn’t be able to edit the company name etc, we don’t need to show the profile section)

**Case 1: Manager -> Income**<br>
If the user is assigned Income (in manager access) then that user will have the following access:

*  The user should be able to add income transaction
*  Only this User should be able to send an invoice
*  This user should only be able to view Income values in the activity screen
*  User should only be able to access the income filter
*  The user will only have access to the Receivable widget (Payable will be blocked)
*  User will have access to Mark as paid

**User Can not**
*  Edit or delete transactions
*  Can not access the dashboard
*  Can not view reports
*  Can not export reports
*  Can not access expense or deposit & withdrawal screens
*  Can not access Payable

**Case 2: Manager -> Expense**<br>
If the user is assigned EXPENSE (in manager access) then that user will have the following access:

*  The user should be able to add expense transaction
*  This user should only be able to view Expense values in the activity screen
*  User should only be able to access the Expense filter
*  User will only have access to the Payable widget (Receivable will be blocked)
*  User will have access to Mark as paid

**User Can not:**
*  Edit or delete transactions
*  Can not access the dashboard
*  Can not view reports
*  Can not export reports
*  Can not access income or deposit & withdrawal screens
*  Can not access Receivables

**Case 3: Manager -> Deposit & Withdrawal**<br>
If the user is assigned DEPOSIT & WITHDRAWAL (in manager access) then that user will have the following access:

*  The user should be able to add deposit & withdrawal transaction
*  This user should only be able to view Deposit & Withdrawal values in the activity screen
*  User should only be able to access the Deposit & Withdrawal filter

**User Can not:**
*  Edit or delete transactions
*  Can not access the dashboard
*  Can not view reports
*  Can not export reports
*  Can not access income or expense screens
*  Can not access Receivables & Payables widget
*  Does not have the Mark as a Paid feature

**Full Access:**<br>
*  Full-access users can not access the billing screens 
*  Can not access the user tab
*  Profile screen and edit profile will be blocked as well
*  Migrate Data can not access

