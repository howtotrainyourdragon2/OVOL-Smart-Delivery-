# UC04 - Delivery Record Management

## Student Information
- Name: Nazmi
- Company: OVOL
- Problem Statement: PS 9B
- Feature: Delivery Record Management

## 1. Description

The Delivery Record Management feature allows OVOL 
warehouse staff to create, view, update and delete 
delivery records in a centralised system.

Delivery information extracted from picking slips 
can be stored and managed before being exported 
to the third-party logistics (3PL) provider.

## 2. Business Problem

Delivery information is being sent to the 3PL 
through photographs of picking slips. The information 
has to be manually entered into a spreadsheet, which 
is time-consuming and may lead to human errors.

## 3. Objective

- Provide a centralised platform to manage delivery records.
- Reduce unnecessary manual data entry.
- Improve the accuracy of delivery information.
- Ensure delivery records are ready for 3PL export.

## 4. Actors

Primary Actor:
- OVOL warehouse staff

Supporting Actor:
- 3PL coordinator

Supporting System Features:
- AI Extraction and Verification
- Special Handling Management
- 3PL Export Management

## 5. Trigger

Warehouse staff access the Delivery Records page 
to manage existing delivery information or create 
a new delivery record when necessary.

## 6. Preconditions

- The warehouse staff has authorised system access.
- Extracted records are available if previously processed.
- Required delivery information is available when 
  creating a new record.

## 7. Postconditions

- Delivery records are successfully stored or updated.
- Invalid information is prevented from being saved.
- Verified delivery records are available for 3PL export.
- Deleted records are removed from the active record list.

## 8. Main Flow

1. Warehouse staff opens the Delivery Records page.
2. The system displays existing delivery records.
3. Staff searches for a record using the DO number 
   or customer name.
4. Staff selects a delivery record.
5. The system displays the complete delivery details.
6. Staff selects Edit to correct the information.
7. Staff updates the required fields.
8. Staff clicks Save Changes.
9. The system validates the updated information.
10. The system saves the changes and displays a 
    success message.
11. The updated record is marked for re-verification 
    before export.

## 9. Alternative Flows

### A1 - Create Delivery Record

1. Staff clicks Create Delivery Record.
2. Staff enters the required delivery information.
3. Staff clicks Save.
4. The system validates the information.
5. The new record is saved as Pending Review.

### A2 - Filter Delivery Records

1. Staff selects a status or special-handling filter.
2. The system displays matching delivery records.
3. Staff can clear the filters to view all records.

### A3 - Delete Delivery Record

1. Staff selects an eligible delivery record.
2. Staff clicks Delete.
3. The system displays a confirmation message.
4. Staff confirms the deletion.
5. The record is removed from the active record list.

### A4 - Cancel Changes

1. Staff selects Cancel while editing a record.
2. The system discards unsaved changes.
3. Staff returns to the Delivery Records page.

## 10. Exception Flows

### E1 - Missing Required Information

If required information is missing, the system 
highlights the incomplete fields and prevents 
the record from being saved.

### E2 - Invalid Weight or Pallet Quantity

If the entered weight or pallet quantity is invalid,
the system displays an error message and requests
a valid value.

### E3 - Duplicate DO Number

If a delivery record with the same DO number 
already exists, the system warns the staff and 
prevents accidental duplication.

### E4 - No Matching Records

If no records match the search or filter, the 
system displays a "No delivery records found" message.

### E5 - Restricted Deletion

If a delivery record has already been exported 
to the 3PL, the system prevents permanent deletion 
to preserve the delivery history.

## 11. CRUD Operations

- Create: Add a new delivery record.
- Retrieve: View, search and filter delivery records.
- Update: Edit existing delivery information.
- Delete: Remove eligible delivery records.

## 12. Delivery Information

Each delivery record contains:

- Delivery Order (DO) number
- Customer name
- Delivery address
- Total order weight
- Pallet quantity, if available
- Delivery remarks
- S&D order indication
- Special-handling information
- Verification and export status

## 13. Business Rules

- Required delivery information must be validated.
- If the delivery address is blank, the customer's 
  account address should be used where available.
- Special items such as foam board, PVC and rolls 
  must be clearly indicated.
- Important delivery remarks must be preserved.
- Pallet quantity is optional when unavailable.
- Unverified records cannot be exported to the 3PL.
- Edited delivery information must be re-verified 
  before export.

## 14. User Journey

1. Staff accesses the Delivery Records page.
2. Staff views existing delivery records.
3. Staff searches or filters for a specific delivery.
4. Staff reviews the delivery information.
5. Staff creates, edits or deletes a record as needed.
6. The system validates and saves the changes.
7. Verified records become available for 3PL export.

## 15. Expected Benefits

- Faster management of delivery information.
- Reduced risk of human errors.
- Easier retrieval of delivery records.
- Better organisation of delivery information.
- Improved coordination between OVOL and the 3PL.
