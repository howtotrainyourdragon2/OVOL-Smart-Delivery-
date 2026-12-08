# UC01 — Staff Account & Dashboard Management

## 1. Project Information

- Project Name: OVOL Smart Operations Management System
- Student Name: Tanay Bidkar
- Use Case ID: UC01
- Feature: Staff Account & Dashboard Management
- Problem Statement: Supporting feature for PS 9B and PS 9C

## 2. Problem Description

The proposed OVOL website supports different business operations, including purchasing and delivery management. Different staff members require access to different functions depending on their job responsibilities.

Without proper account management and access control, unauthorised users may access or modify information that is unrelated to their responsibilities.

Staff also need a central dashboard to access the relevant features and monitor their work without navigating through multiple separate systems.

## 3. Proposed Solution

Develop a centralised staff account management system that allows authorised employees to securely log in, access relevant features and monitor operational activities through a shared dashboard.

Administrators can create, view, update and deactivate staff accounts and assign appropriate access permissions.

## 4. Objectives

- Provide secure access to the website.
- Manage staff accounts in one centralised location.
- Restrict access based on staff roles.
- Provide an overview of purchasing and delivery operations.
- Improve accountability through staff activity records.

## 5. Actors

**Primary Actors:**
- Administrator
- Warehouse staff
- Purchasing staff

**Supporting Actors:**
- Authentication system
- Staff account database
- Purchasing and delivery modules

## 6. Preconditions

- The website is available.
- The staff member has an existing active account.
- The administrator has permission to manage accounts.
- Staff credentials and assigned roles are stored in the database.

## 7. Trigger

A staff member opens the OVOL website to access their work-related functions, or an administrator wishes to manage staff accounts.

## 8. Main Flow

1. The staff member opens the website.
2. The system displays the login page.
3. The staff member enters their username or email and password.
4. The system validates the credentials and account status.
5. The system identifies the staff member's assigned role.
6. The staff member is redirected to the main operations dashboard.
7. The dashboard displays information relevant to the staff member's permissions.
8. The staff member selects either the purchasing or delivery module, depending on their assigned role.
9. The system grants access to the authorised module.
10. Important staff activities are recorded.
11. The staff member completes their work.
12. The staff member logs out.
13. The system ends the session and returns to the login page.

## 9. Alternative Flows

### A1 — Create Staff Account

1. The administrator opens Staff Management.
2. The administrator selects Create Account.
3. The system displays an account creation form.
4. The administrator enters the staff member's details and assigned role.
5. The system validates the information.
6. The administrator confirms account creation.
7. The system saves the new account and displays a success message.

### A2 — View and Search Staff Accounts

1. The administrator opens the staff account list.
2. The administrator searches by staff name, staff ID or email.
3. The system displays matching accounts.
4. The administrator selects an account to view its details.

### A3 — Update Staff Account

1. The administrator selects an existing account.
2. The administrator selects Edit.
3. The administrator updates staff details or permissions.
4. The system validates and saves the changes.
5. A confirmation message is displayed.

### A4 — Deactivate Staff Account

1. The administrator selects an account.
2. The administrator selects Deactivate.
3. The system displays a confirmation message.
4. The administrator confirms the action.
5. The system disables the account while preserving its activity history.

### A5 — Change Password

1. The staff member opens their profile settings.
2. The staff member selects Change Password.
3. The staff member enters their current and new passwords.
4. The system validates the information.
5. The password is securely updated.

## 10. Exception Flows

- Invalid credentials: Display an error message and allow the staff member to try again.
- Inactive account: Deny access and advise the staff member to contact an administrator.
- Missing required fields: Highlight incomplete fields.
- Duplicate username or email: Prevent account creation until a unique value is entered.
- Unauthorised access: Deny access to restricted pages and functions.
- Invalid password: Display the applicable password requirements.
- No matching account: Display a no-results message.
- Expired session: Redirect the staff member to the login page.
- Last active administrator: Prevent deactivation if it would leave the system without an administrator.

## 11. Postconditions

- Successfully authenticated staff can access authorised features.
- Staff account changes are saved in the database.
- Deactivated accounts cannot access the website.
- Relevant staff activities are recorded.
- The dashboard reflects available operational information.

## 12. CRUD Operations

| Operation | Function |
|---|---|
| Create | Create new staff accounts |
| Retrieve | View and search staff accounts |
| Update | Update staff information, roles and permissions |
| Delete | Logically delete accounts through deactivation |

## 13. Data Requirements

Staff account information:

- Staff ID
- Full name
- Username
- Email address
- Secure password hash
- Staff role
- Account status
- Account creation date
- Last login date and time

Activity record information:

- Activity ID
- Staff ID
- Action performed
- Related record or module
- Date and time

## 14. Business Rules and Validation

- Each staff account must have a unique identifier.
- Usernames and email addresses must be unique.
- Passwords must not be stored in plain text.
- Only authorised administrators can manage staff accounts.
- Warehouse staff can access delivery-related features.
- Purchasing staff can access purchasing-related features.
- Administrators can access both modules.
- Access restrictions must be enforced by the system, not only by hiding navigation buttons.
- Inactive accounts cannot log in.
- Staff activity history must be preserved when an account is deactivated.
- Staff can only view dashboard information they are authorised to access.

## 15. System Integration and Proposed Prototype Screens

This feature supports all other use cases.

- UC02: Purchasing Document Extraction & Management
- UC03: PO Comparison & Discrepancy Management
- UC04: AI Picking Slip Extraction & Sorting
- UC05: Delivery Records & Export Management

The dashboard displays relevant information from these modules, such as purchase orders awaiting comparison, unresolved discrepancies, delivery records awaiting verification and export activity.

Proposed screens:

1. Staff Login
2. Operations Dashboard
3. Staff Account List
4. Create Staff Account
5. View Staff Account
6. Edit Staff Account
7. Deactivate Account Confirmation
8. Staff Profile and Password Settings
9. Staff Activity History
10. Login and Access Error States
