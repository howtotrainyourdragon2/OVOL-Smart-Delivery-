# UC05 — Delivery Records & Export Management

## 1. Project Information

- Project Name: OVOL Smart Operations Management System
- Student Name: Nazmi
- Use Case ID: UC05
- Feature: Delivery Records & Export Management
- Problem Statement: PS 9B — Delivery Note Photos to 3PL

## 2. Problem Description

OVOL warehouse staff currently send photographs of picking slips to a third-party logistics provider, who manually transfers the delivery information into spreadsheets.

This process makes delivery information more difficult to organise, search, update and share efficiently.

There is a need for a centralised system that manages verified delivery information and generates structured digital spreadsheets for the logistics provider.

## 3. Proposed Solution

Develop a delivery record management system that receives extracted and verified delivery information from UC04.

Warehouse staff can create, view, update, search, filter and delete eligible delivery records through a centralised interface.

The system also allows warehouse staff to select verified delivery records, preview their information and generate Excel spreadsheets for the 3PL provider. Previously generated exports are maintained for future reference.

## 4. Objectives

- Centralise delivery information in one system.
- Improve the organisation and accessibility of delivery records.
- Allow staff to correct inaccurate delivery information.
- Reduce repeated manual data entry.
- Generate structured Excel spreadsheets for the 3PL provider.
- Preserve important delivery remarks and special-handling information.
- Maintain a history of previously generated exports.

## 5. Actors

**Primary Actor:**
- Warehouse staff

**Supporting Actors:**
- Administrator
- Third-party logistics provider
- AI Picking Slip Extraction & Sorting module
- Delivery record database
- Excel export system

The third-party logistics provider receives the generated spreadsheet and does not require an account in the proposed website.

## 6. Preconditions

- The warehouse staff member is logged in.
- The staff member has permission to manage delivery records.
- Delivery information is available from UC04 or a confirmed manual source.
- Records selected for export must be verified.
- The Excel generation function is available.

## 7. Trigger

Warehouse staff need to manage delivery records or prepare a digital delivery spreadsheet for the 3PL provider.

## 8. Main Flow

1. The warehouse staff member opens the Delivery Records page.
2. The system retrieves existing delivery records from the database.
3. The system displays the DO number, customer name, delivery information, special-handling flags and record statuses.
4. The staff member searches or filters the records when necessary.
5. The staff member selects a delivery record to view its complete information.
6. The staff member confirms that the required delivery records are ready for export.
7. The staff member selects one or more verified delivery records.
8. The staff member selects Export to Excel.
9. The system validates the selected records.
10. The system displays a spreadsheet preview containing the required delivery information.
11. The staff member reviews the spreadsheet preview.
12. The staff member confirms the export.
13. The system generates an Excel file containing the selected delivery records.
14. The system saves the export information in the export history.
15. The system records that the selected delivery record versions have been exported.
16. The system displays a successful export message.
17. The staff member downloads the generated Excel file.
18. The staff member shares the spreadsheet with the 3PL provider through an approved communication channel.
19. The 3PL provider uses the digital delivery information to prepare driver dispatch activities.

## 9. Alternative Flows

### A1 — Manually Create Delivery Record

1. The staff member selects Create Delivery Record.
2. The system displays a delivery record creation form.
3. The staff member enters the required delivery information from a confirmed source.
4. The system validates the entered information.
5. The staff member selects Save.
6. The system creates the record with a Pending Review status.
7. The record is made available to UC04 for verification.

### A2 — Search and Filter Delivery Records

1. The staff member opens the Delivery Records page.
2. The staff member enters a customer name or DO number.
3. The staff member selects relevant status or special-handling filters.
4. The system displays matching records.
5. The staff member selects a record to view its details.

### A3 — Edit Delivery Record

1. The staff member selects an existing delivery record.
2. The staff member selects Edit.
3. The system displays the current information.
4. The staff member updates the required fields.
5. The system validates the updated information.
6. The staff member selects Save Changes.
7. The system saves the updated record.
8. The updated record is marked Pending Review.
9. The record is made available to UC04 for re-verification.
10. Exporting the updated record is restricted until verification is completed.

### A4 — Delete Delivery Record

1. The staff member selects an eligible delivery record.
2. The staff member selects Delete.
3. The system displays a confirmation message.
4. The staff member confirms deletion.
5. The system removes the eligible record.
6. The delivery record list is updated.

### A5 — Save Export Draft

1. The staff member selects verified delivery records.
2. The system displays the spreadsheet preview.
3. The staff member selects Save Draft instead of generating the spreadsheet.
4. The system stores the selected records as an export draft.
5. The staff member can return later to modify or complete the export.

### A6 — View Export History

1. The staff member opens Export History.
2. The system displays previous exports, including file names, export dates and record quantities.
3. The staff member selects a previous export.
4. The system displays its export details.
5. The staff member downloads the previously generated spreadsheet if required.

### A7 — Generate Corrected Export

1. The staff member identifies an error in a previously exported delivery record.
2. The staff member updates the current delivery record.
3. The updated information is sent to UC04 for re-verification.
4. After successful verification, the staff member generates a corrected export.
5. The system preserves the original export and records the corrected version separately.
6. The staff member shares the corrected spreadsheet with the 3PL provider.

### A8 — Delete Export Draft

1. The staff member opens the export draft list.
2. The staff member selects an eligible draft.
3. The staff member selects Delete.
4. The system displays a confirmation message.
5. The staff member confirms deletion.
6. The system removes the export draft without deleting the associated delivery records.

## 10. Exception Flows

- Missing required information: Highlight incomplete fields and prevent verification or export.
- Duplicate DO number: Warn the staff member and request review of the existing record.
- Invalid weight: Display an error and request a valid weight.
- Invalid pallet quantity: Request a valid quantity or allow the field to remain blank when unavailable.
- No matching delivery records: Display a no-results message and allow filters to be reset.
- No records selected: Prevent export and request at least one delivery record.
- Unverified delivery record: Exclude the record from export until verification is completed.
- Record changed after export selection: Revalidate the record and require a refreshed preview.
- Previously exported record: Display a warning and require confirmation before intentional re-export.
- Restricted deletion: Prevent permanent deletion of delivery records associated with completed exports.
- Excel generation failure: Display an error, retain the selected records and allow the staff member to retry.
- Cancelled operation: Return to the previous page without saving unconfirmed changes.

## 11. Postconditions

- Delivery records are centrally stored and accessible to authorised staff.
- Created or edited records are marked Pending Review until verified.
- Successfully generated Excel files contain verified delivery information.
- Export details and associated record versions are saved.
- Previous export files remain available for reference.
- The 3PL provider receives structured delivery information when the staff member shares the generated file.

## 12. CRUD Operations

| Operation | Function |
|---|---|
| Create | Create delivery records and export drafts |
| Retrieve | View delivery records, export drafts and export history |
| Update | Edit delivery information and export draft selections |
| Delete | Delete eligible delivery records and export drafts |

## 13. Data Requirements

Delivery record information:

- Delivery record ID
- Delivery Order (DO) number
- Customer name
- Delivery address
- Total order weight
- Weight unit
- Pallet quantity, where available
- Delivery remarks
- S&D order indication
- Special-handling flags
- Associated picking slip ID, where available
- Verification status
- Record version
- Export status
- Created by
- Creation and update dates

Export record information:

- Export ID
- Export file name
- Selected delivery record IDs and versions
- Number of exported records
- Export date and time
- Exported by
- Export status
- Generated file

## 14. Business Rules and Validation

- Delivery records must have a unique DO number within the applicable delivery scope.
- Required delivery information must be completed before verification.
- Weight must be a valid positive numeric value.
- Pallet quantity must be a valid non-negative whole number when provided.
- Pallet quantity may remain blank when unavailable.
- Original delivery remarks and confirmed special-handling information must be preserved.
- New and edited delivery records must undergo verification.
- Only verified delivery record versions can be exported.
- Selected records must be revalidated immediately before Excel generation.
- Previously completed exports must be preserved.
- Records associated with completed exports cannot be permanently deleted.
- Corrected delivery information must be re-verified before a new export is generated.
- Export status indicates that an Excel file has been successfully generated. It does not indicate that the 3PL has received the file or that the delivery has been completed.
- The Excel spreadsheet must contain all required delivery information.
- The final spreadsheet format must follow the client's confirmed requirements.

## 15. System Integration and Proposed Prototype Screens

UC01 provides authenticated warehouse staff access to the delivery module.

UC05 receives verified delivery information from UC04 and allows warehouse staff to manage delivery records and generate Excel spreadsheets.

When delivery information is created manually or edited, the record is passed back to UC04 for verification.

UC05 provides delivery record counts, pending review counts and export information to the shared operations dashboard.

Proposed screens:

1. Delivery Records Dashboard
2. Delivery Record List
3. Create Delivery Record
4. View Delivery Record
5. Edit Delivery Record
6. Delete Record Confirmation
7. Select Records for Export
8. Excel Spreadsheet Preview
9. Export Draft List
10. Edit Export Draft
11. Export Success
12. Export History
13. View Export Details
14. Validation and Export Error States
