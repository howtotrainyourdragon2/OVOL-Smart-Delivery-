# Use Case 05: Delivery Records & Export Management

## Project Information
- Company: OVOL Singapore
- Project: OVOL Smart Warehouse & Delivery Management System
- Member: Nazmi
- Problem Statement: PS 9B - Delivery Note Photos to 3PL

## 1. Description

The Delivery Records & Export Management System allows
warehouse staff to manage verified delivery information
received from the AI Picking Slip Extraction & Sorting System.

Staff can create, view, update, search and manage delivery
records through a centralised interface.

The system also allows staff to select delivery records,
prepare export drafts and generate structured Excel
spreadsheets for sharing with the third-party logistics
provider (3PL).

## 2. Business Problem

OVOL warehouse staff currently send photographs of picking
slips to the 3PL.

The 3PL manually enters the delivery information into Excel
spreadsheets for job coordination and driver dispatch.

This creates additional manual work and may result in
incorrect or missing delivery information.

A centralised delivery record and export system is proposed
to provide an organised digital alternative to sending
picking slip photographs.

## 3. Objective

- Centralise verified delivery information.
- Allow staff to manage and retrieve delivery records.
- Reduce repeated manual data entry.
- Provide accurate digital delivery information to the 3PL.
- Generate structured Excel spreadsheets.
- Maintain delivery record and export history.

## 4. Actors

Primary Actor:
- Warehouse Staff

Secondary Actors:
- Warehouse Supervisor
- System Administrator

External Actor:
- Third-Party Logistics Provider (3PL)

## 5. Trigger

Warehouse staff receive verified delivery information
from Najib's AI Picking Slip Extraction & Sorting System
and want to manage or export the information.

## 6. Preconditions

- Warehouse staff are logged in.
- The staff member has access to the delivery records module.
- Verified picking slip information is available when
  importing delivery information.
- Required delivery fields are completed before final export.

## 7. Postconditions

- Delivery information is stored as structured delivery records.
- Staff can retrieve and manage delivery information.
- Selected records are included in an export draft.
- A structured Excel spreadsheet is generated.
- The generated spreadsheet is available for staff to
  download and share with the 3PL.
- Export details and history are recorded.

## 8. Main Flow

### Scenario A: Create Delivery Record

1. Warehouse staff open Delivery Records.
2. The system displays existing delivery records.
3. The staff member selects Create Delivery Record.
4. The system displays available verified picking slip information.
5. The staff member selects the relevant verified picking slip.
6. The system fills in the structured delivery information.
7. The staff member reviews the delivery record.
8. The system validates the required fields and checks
   for duplicate records.
9. The staff member confirms the creation.
10. The system saves the delivery record.
11. The record appears in the delivery records list.

### Scenario B: View and Manage Delivery Records

1. The staff member opens Delivery Records.
2. The system displays existing delivery records.
3. The staff member searches, sorts or filters the records.
4. The staff member selects a delivery record.
5. The system displays the full delivery information.
6. The staff member selects Edit when changes are required.
7. The staff member updates the permitted information.
8. The system validates the updated information.
9. The staff member confirms the changes.
10. The system saves the updated delivery record.

### Scenario C: Create Export Draft

1. The staff member opens Delivery Records.
2. The staff member selects one or more delivery records.
3. The staff member selects Create Export Draft.
4. The system creates an export draft containing the
   selected delivery records.
5. The system displays the export preview.
6. The staff member reviews the selected records.
7. The staff member adds or removes records when necessary.
8. The system saves the export draft.

### Scenario D: Generate Excel Spreadsheet

1. The staff member opens an export draft.
2. The system displays the selected delivery records
   in a structured spreadsheet preview.
3. The staff member reviews the information.
4. The system validates all required export fields.
5. The staff member confirms the export.
6. The system generates an Excel spreadsheet.
7. The system records the export date, staff member
   and included delivery records.
8. The staff member downloads the spreadsheet.
9. The staff member shares the spreadsheet with the 3PL
   using an appropriate communication channel.

### Scenario E: Manage Export History

1. The staff member opens Export History.
2. The system displays previously generated spreadsheets.
3. The staff member searches or filters export records.
4. The staff member selects an export record.
5. The system displays export details and included deliveries.
6. The staff member downloads the original generated
   spreadsheet when required.

## 9. Alternative Flow

- The staff member manually creates a delivery record
  when necessary and verifies the entered information.
- The staff member saves incomplete delivery information
  as a draft.
- The staff member edits an eligible delivery record.
- The staff member removes an unused draft delivery record.
- The staff member creates an export draft for later use.
- The staff member adds or removes records from an export draft.
- The staff member downloads a previously generated spreadsheet.
- The staff member creates a corrected export if delivery
  information changes after a previous export.

## 10. Exception Flow

- Unverified picking slip:
  The system prevents it from being imported.

- Duplicate delivery record:
  The system warns the staff member and prevents unintended
  duplicate creation.

- Missing required delivery information:
  The system highlights the incomplete fields and prevents
  final export.

- Invalid weight or pallet quantity:
  The system displays a validation error.

- No records selected:
  The system prevents export draft creation.

- Delivery information changes after export:
  The system identifies the need for a corrected export
  while retaining the previous export history.

- Excel generation failure:
  The system displays an error and retains the export draft
  for another attempt.

- Unauthorised modification:
  The system prevents restricted changes.

## 11. CRUD Operations

### Delivery Records

| Operation | Functionality |
|-----------|---------------|
| Create | Create delivery records from verified information or manual entry |
| Retrieve | View, search, sort and filter delivery records |
| Update | Edit permitted delivery information and record status |
| Delete | Remove unused draft delivery records |

### Export Management

| Operation | Functionality |
|-----------|---------------|
| Create | Create export drafts and generate Excel spreadsheets |
| Retrieve | View export drafts, export details and export history |
| Update | Add or remove delivery records from export drafts |
| Delete | Delete unused export drafts |

## 12. Business Rules and Validation

- Only authorised staff can manage delivery records.
- Imported picking slip information must be verified.
- Manually created delivery records must be reviewed
  before export.
- Duplicate delivery records must be prevented.
- Customer names and delivery addresses are required.
- Delivery Order numbers must be recorded.
- Weight must contain a valid numeric value and unit.
- Pallet quantity must be recorded if available.
- Missing pallet quantities must not be treated as zero.
- Original delivery remarks must be preserved.
- Special-item indicators must be included in the export.
- Delivery records with missing required information
  cannot be exported.
- At least one eligible delivery record must be selected
  before generating an Excel spreadsheet.
- Generated spreadsheets must be retained in export history.
- Previously generated spreadsheets must not be silently changed.
- Changes to previously exported records require a
  corrected export when relevant.
- Finalised records must be retained for traceability.
- The system does not replace the 3PL's driver dispatch system.

## 13. Excel Export Information

The spreadsheet contains the following required
delivery information:

| Column | Description |
|--------|-------------|
| DO Number | Delivery Order reference |
| Customer Name | Customer receiving the delivery |
| Delivery Address | Destination of the delivery |
| Total Order Weight | Total delivery weight with unit |
| Pallet Quantity | Number of pallets, if available |
| Delivery Remarks | Original delivery instructions |
| Special Items / S&D | Indicator for foam board, PVC, rolls or related S&D orders |

Additional information may be included if available
and useful to the 3PL:

- Requested delivery date
- Requested delivery time
- Delivery restrictions
- Urgent delivery indicator
- Special handling instructions

The final spreadsheet format should be reviewed against
the 3PL's actual operational requirements.

## 14. User Journey

| Stage | User Action | System Response |
|-------|-------------|-----------------|
| Receive Information | Select verified picking slip | Retrieve structured delivery information |
| Create Record | Review and confirm delivery details | Validate and save record |
| Manage Records | Search, filter or edit records | Display and update delivery information |
| Select Records | Select deliveries for export | Create export draft |
| Preview | Review selected delivery information | Display spreadsheet preview |
| Finalise | Confirm export | Validate and generate Excel file |
| Share | Download and share spreadsheet | Provide digital delivery information |
| History | Retrieve previous export | Display original export details |

## 15. Expected Benefits

- Reduced manual data entry for the 3PL.
- Improved accuracy of delivery information.
- Faster preparation of delivery spreadsheets.
- Better organisation of delivery records.
- Easier retrieval of previous delivery information.
- Improved traceability through export history.
- Reduced reliance on sending picking slip photographs.
