# UC01 – Account Management & Authentication

## Student Information

- Name: Tanay Bidkar
- Company: OVOL
- Problem Statement: PS 9B – Delivery Note Photos to 3PL
- Feature: Account Management & Authentication

---

# 1. Use Case Description

The Account Management & Authentication feature allows authorized users to securely access the OVOL Smart Delivery Coordinator system.

Users can create accounts, log in, reset forgotten passwords, manage profile information, and maintain secure authenticated sessions before accessing operational modules such as Picking Slips, AI Extraction & Verification, Special Handling, Delivery Records, and 3PL Export.

This feature serves as the entry point to the entire system and ensures that only authorized personnel can perform delivery coordination activities.

---

# 2. Business Problem

OVOL requires a secure internal system for managing delivery operations and logistics workflows.

Without a centralized authentication system:

- Unauthorized users may gain access to sensitive delivery information.
- Staff cannot be individually identified when performing actions.
- User activities cannot be properly tracked.
- Password management becomes inconsistent.
- Access control across different modules becomes difficult.

A secure account management system is required to ensure user accountability, data security, and controlled access to business operations.

---

# 3. Objectives

- Allow authorized users to create accounts.
- Provide secure login functionality.
- Support password recovery and reset processes.
- Maintain user profile information.
- Improve access security.
- Support session management through Remember Me functionality.
- Protect sensitive operational data from unauthorized access.

---

# 4. Actors

### Primary Actors

- Warehouse Staff
- Operations Staff
- Managers

### Supporting System Features

- Dashboard
- Picking Slip Management
- AI Extraction & Verification
- Special Handling Management
- Delivery Record Management
- 3PL Export Management

---

# 5. Trigger

The use case begins when a user attempts to access the OVOL Smart Delivery Coordinator system.

---

# 6. Preconditions

- User has access to the system.
- User possesses valid account credentials.
- System is available and operational.
- User has an assigned role and permissions.

---

# 7. Postconditions

- User is successfully authenticated.
- User session is created.
- User gains access to authorized modules.
- Account information is securely stored.
- Password changes are updated successfully.
- Unauthorized access attempts are rejected.

---

# 8. Main Success Flow

### Login

1. User opens the login page.
2. User enters username or email.
3. User enters password.
4. User selects Remember Me if required.
5. User clicks Login.
6. System validates credentials.
7. System authenticates the user.
8. System creates a user session.
9. System redirects the user to the dashboard.

---

# 9. Alternative Flows

## A1 – Create Account

1. User selects Create Account.
2. System displays registration form.
3. User enters required account information.
4. User submits the form.
5. System validates the information.
6. System creates the account.
7. System displays a success message.
8. User proceeds to login.

---

## A2 – Forgot Password

1. User selects Forgot Password.
2. System displays password recovery screen.
3. User enters registered email or username.
4. System verifies the account.
5. System allows password reset.
6. User creates a new password.
7. System updates account credentials.

---

## A3 – Update Profile Information

1. User accesses Profile Settings.
2. User updates profile details.
3. System validates information.
4. System saves changes.
5. System displays confirmation message.

---

## A4 – Logout

1. User selects Logout.
2. System terminates the session.
3. User is redirected to the login page.

---

# 10. Exception Flows

## E1 – Invalid Username

If the username does not exist, the system displays an appropriate error message.

---

## E2 – Incorrect Password

If the password is incorrect, the system denies access and requests another login attempt.

---

## E3 – Existing Username

If a username already exists during registration, the system requests a different username.

---

## E4 – Existing Email Address

If an email is already registered, the system prevents duplicate account creation.

---

## E5 – Weak Password

If password requirements are not met, the system displays validation guidance.

---

## E6 – Password Mismatch

If Password and Confirm Password do not match, the system prevents account creation or password reset.

---

## E7 – Session Expired

If a session expires due to inactivity, the system redirects the user to the login page.

---

# 11. CRUD Operations

| Operation | Description |
|------------|------------|
| Create | Register a new user account |
| Retrieve | View account and profile information |
| Update | Edit profile information, update password, reset password |
| Delete | Deactivate or remove user account |

---

# 12. Account Information

Each account contains:

- User ID
- Employee ID
- Full Name
- Username
- Email Address
- Password (encrypted)
- User Role
- Account Status
- Last Login Date
- Created Date

---

# 13. Business Rules

- Username must be unique.
- Email address must be unique.
- Passwords must meet security requirements.
- User authentication is required before accessing any module.
- Passwords must be stored securely.
- Only authorized users may access protected system features.
- Remember Me functionality should maintain user sessions securely.
- Inactive accounts may be disabled by administrators.

---

# 14. User Journey

User

→ Access Login Page

→ Enter Credentials

→ System Validates Credentials

→ User Authenticated

→ Dashboard Access Granted

→ Access Assigned Modules

→ Manage Profile Information

→ Logout When Finished

---

# 15. Expected Benefits

- Improved system security.
- Controlled access to business data.
- Better accountability through user identification.
- Reduced unauthorized access risks.
- Easier password recovery and account management.
- Improved user experience when accessing operational modules.
- Strong foundation for all other system functions.
