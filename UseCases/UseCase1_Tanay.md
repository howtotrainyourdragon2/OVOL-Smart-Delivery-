# UC01 - Staff, Access & Operations Management

## Project Information

- Company: OVOL Singapore
- Project: OVOL Smart Warehouse & Delivery Management System
- Member: Tanay
- Problem Statement: Supporting PS 9B and PS 9C

## 1. Description

The Staff, Access & Operations Management System allows
authorised staff to log in and access the website based
on their assigned roles and departments.

Administrators can create, view, update and manage staff
accounts, while managers can assign tasks and monitor
purchasing and warehouse delivery activities through
a centralised dashboard.

## 2. Business Problem

The proposed website contains multiple modules used
by different departments.

Without proper access management, staff may access
information that is unrelated to their responsibilities.

A centralised staff management and dashboard system
is proposed to improve staff accountability and
organisation of daily operations.

## 3. Objective

- Provide secure staff login and logout.
- Manage staff accounts.
- Control access based on staff roles.
- Assign and monitor operational tasks.
- Display purchasing and delivery information.
- Maintain staff activity history.

## 4. Actors

Primary Actor:
- System Administrator

Secondary Actors:
- Purchasing Staff
- Warehouse Staff
- Operations Manager

## 5. Trigger

A staff member wants to access the website, or an
administrator wants to manage staff accounts and
operational tasks.

## 6. Preconditions

- The website is available.
- The administrator has an active account.
- Valid login credentials are available.
- The administrator has permission to manage staff accounts.

## 7. Postconditions

- The administrator successfully accesses the website.
- Staff accounts are created and updated.
- Staff roles and departments are assigned.
- Operational tasks are assigned to staff.
- Important staff activities are recorded.

## 8. Main Flow - Successful Staff and Operations Management

1. The administrator opens the login page.

2. The administrator enters valid login credentials.

3. The system validates the credentials and displays
   the Operations Dashboard.

4. The administrator views purchasing and warehouse
   delivery statistics.

5. The administrator opens Staff Management.

6. The administrator selects Add Staff.

7. The administrator enters the staff member's details,
   department, role and initial password.

8. The system validates and creates the staff account.

9. The administrator searches for and views the new account.

10. The administrator edits the staff account details
    and saves the changes.

11. The administrator deletes a separate unused staff
    account after confirming the deletion.

12. The administrator opens Task Management.

13. The administrator creates a task and assigns it
    to an active staff member.

14. The system saves and displays the assigned task.

15. The administrator opens Activity History to view
    the recorded staff management actions.

16. The administrator returns to the dashboard.

17. The administrator logs out successfully.

## 9. Alternative and Exception Flows

### Alternative Flow 1 - Invalid Login Credentials

1. The staff member enters an incorrect username
   or password.
2. The system displays an invalid credentials message.
3. The system prevents access to the dashboard.
4. The staff member enters the correct credentials.
5. The system grants access.
6. The main flow continues.

### Alternative Flow 2 - Missing Staff Information

1. The administrator attempts to create a staff account
   without completing a required field.
2. The system highlights the missing information.
3. The system prevents account creation.
4. The administrator completes the required information.
5. The system validates and creates the account.
6. The main flow continues.

### Alternative Flow 3 - Duplicate Staff Account

1. The administrator enters an existing username
   when creating a staff account.
2. The system detects the duplicate username.
3. The system displays a warning.
4. The administrator enters a different username.
5. The system validates and creates the account.
6. The main flow continues.

## 10. CRUD Operations

| Operation | Functionality |
|-----------|---------------|
| Create | Create staff accounts and task assignments |
| Retrieve | View and search staff accounts, tasks and activity history |
| Update | Edit staff details, roles and task statuses |
| Delete | Delete unused staff accounts with no activity records |

Staff accounts with existing activity records will
be deactivated instead of permanently deleted.

## 11. Business Rules and Validation

- Only registered staff can access the website.
- Each username must be unique.
- Required staff information must be completed.
- Email addresses must use a valid format.
- Passwords must not be stored as plain text.
- Only administrators can manage staff accounts.
- Staff can only access modules permitted by their roles.
- Tasks must be assigned to active and authorised staff.
- Accounts with existing activity records must be retained.
- Important activity records must not be modified or deleted.

## 12. Staff Information

- Staff ID
- Full name
- Username
- Email address
- Department
- Role
- Account status

Proposed departments:
- Purchasing
- Warehouse
- Administration

Proposed roles:
- Administrator
- Purchasing Staff
- Warehouse Staff
- Operations Manager

## 13. User Journey

| Stage | User Action | System Response |
|-------|-------------|-----------------|
| Login | Enter credentials | Validate login |
| Dashboard | View operations | Display relevant statistics |
| Create | Register staff account | Validate and save account |
| Retrieve | Search and view staff | Display staff information |
| Update | Edit staff details | Save updated information |
| Delete | Remove unused account | Confirm and delete account |
| Task Management | Assign task | Save task assignment |
| Activity History | View staff activities | Display recorded actions |
| Logout | End session | Return to login page |

## 14. Expected Benefits

- Improved staff accountability.
- Better control over system access.
- Easier management of staff accounts.
- More organised operational tasks.
- Improved visibility of purchasing and delivery activities.
