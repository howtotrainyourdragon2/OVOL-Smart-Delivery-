# UC05 - Delivery Records & Export Management

## Project Information

- Company: OVOL Singapore
- Project: OVOL Smart Warehouse & Delivery Management System
- Member: Nazmi
- Problem Statement: PS 9B - Delivery Note Photos to 3PL

## 1. Description

The Delivery Records & Export Management System allows
warehouse staff to receive verified delivery information
from the AI Picking Slip Extraction & Sorting System.

Staff can create, view, update and delete eligible delivery
records. They can also select multiple delivery records,
preview the information and generate an Excel spreadsheet
to be shared with the third-party logistics provider (3PL).

## 2. Business Problem

OVOL warehouse staff currently send photographs of picking
slips to the 3PL, who manually enter the delivery
information into Excel spreadsheets.

This process is time-consuming and may result in human
errors or missing delivery information.

## 3. Objective

- Centralise delivery information.
- Reduce repeated manual data entry.
- Allow staff to manage delivery records easily.
- Generate Excel spreadsheets for the 3PL.
- Maintain a history of generated exports.

## 4. Actors

Primary Actor:
- Warehouse Staff

Secondary Actor:
- Warehouse Supervisor

External Actor:
- Third-Party Logistics Provider (3PL)

Supporting System:
- AI Picking Slip Extraction & Sorting System (Najib)

## 5. Trigger

Warehouse staff receive verified picking slip information
and need to prepare delivery records for the 3PL.

## 6. Preconditions

- The staff member is logged in.
- The staff member has access to Delivery Records.
- Verified picking slip information is available
  from Najib's system.

## 7. Postconditions

- Delivery records are successfully saved.
- Selected delivery records are exported into Excel.
- The Excel file is available for download.
- The generated export is recorded in the export history.

## 8. Main Flow - Successful Delivery Management and Export

1. The staff member opens Delivery Records.

2. The system displays existing delivery records.

3. The staff member selects Import Verified Information.

4. The system displays verified picking slip information
   received from Najib's system.

5. The staff member selects a verified picking slip.

6. The system fills in the relevant delivery information.

7. The staff member reviews and saves the delivery record.

8. The system validates the information and creates the record.

9. The staff member searches for and views the delivery record.

10. The staff member edits the delivery information
    where necessary and saves the changes.

11. The staff member deletes an unwanted draft delivery
    record after confirming the deletion.

12. The staff member selects the completed delivery
    records for export.

13. The staff member selects Export to Excel.

14. The system displays a spreadsheet preview.

15. The staff member reviews and confirms the export.

16. The system validates the selected delivery records.

17. The system generates an Excel spreadsheet.

18. The staff member downloads the Excel file to share
    with the 3PL.

19. The system records the generated spreadsheet
    in Export History.

20. The staff member can view and download the
    previously generated spreadsheet from Export History.

## 9. Alternative and Exception Flows

### Alternative Flow 1 - Missing or Invalid Information

1. The staff member creates or edits a delivery record.
2. Required information is missing or invalid.
3. The system highlights the affected fields.
4. The system prevents the incomplete record from
   being marked as ready for export.
5. The staff member corrects the information.
6. The system validates and saves the corrected record.
7. The main flow continues.

### Alternative Flow 2 - Duplicate Delivery Record

1. The staff member selects a verified picking slip
   that has already been imported.
2. The system detects the existing delivery record.
3. The system displays a duplicate record warning.
4. The system prevents duplicate record creation.
5. The staff member views the existing delivery record
   instead.
6. The main flow continues.

### Alternative Flow 3 - No Delivery Records Selected

1. The staff member selects Export to Excel without
   selecting any delivery records.
2. The system displays a warning requesting the staff
   member to select at least one record.
3. The staff member selects the required delivery records.
4. The system displays the Excel export preview.
5. The main flow continues.

## 10. CRUD Operations

| Operation | Functionality |
|-----------|---------------|
| Create | Create delivery records from verified picking slips |
| Retrieve | View, search, filter and retrieve delivery records and exports |
| Update | Edit delivery records before export |
| Delete | Delete unwanted draft delivery records |

## 11. Business Rules and Validation

- Only verified picking slip information can be imported.
- Duplicate delivery records must be prevented.
- Required delivery information must be completed
  before export.
- Total order weight must be a valid positive number.
- Pallet quantity must be a valid whole number if provided.
- Unavailable pallet quantity must not be treated as zero.
- Original delivery remarks must be preserved.
- Special items and delivery restrictions must be included
  in the exported information.
- At least one delivery record must be selected for export.
- Only completed delivery records can be exported.
- Only eligible draft delivery records can be deleted.
- Previously exported records and spreadsheets must
  be retained for reference.

## 12. Delivery Information

The delivery record and Excel spreadsheet will contain:

- Delivery Order (DO) number
- Customer name
- Delivery address
- Total order weight and unit
- Pallet quantity, if available
- Delivery remarks
- Special items / S&D indicator

Special items include:
- Foam board
- PVC
- Rolls

Additional delivery instructions, where available,
will be retained in the delivery remarks.

## 13. User Journey

| Stage | User Action | System Response |
|-------|-------------|-----------------|
| Import | Select verified picking slip | Retrieve delivery information |
| Create | Review and save information | Create delivery record |
| Retrieve | Search and view records | Display delivery details |
| Update | Edit delivery information | Validate and save changes |
| Delete | Remove unwanted draft | Confirm and delete draft |
| Select | Select delivery records | Prepare selected records |
| Preview | Review Excel preview | Display structured information |
| Export | Confirm and download Excel | Generate spreadsheet |
| History | View previous exports | Display export history |

## 14. Expected Benefits

- Reduced manual data entry for the 3PL.
- Faster preparation of delivery information.
- Improved accuracy of delivery records.
- Easier management of delivery information.
- Improved retrieval of previous Excel exports.
- Reduced reliance on picking slip photographs.
