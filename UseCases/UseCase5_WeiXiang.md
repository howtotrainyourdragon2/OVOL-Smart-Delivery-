**3PL Export Management**


Name: SIM WEI XIANG
Company: OVOL
Problem Statement: PS 9B
Feature: 3PL Export Management

**1. Description**

The 3PL Export Management feature allows OVOL warehouse staff to select verified delivery records and generate Excel spreadsheets for the third-party logistics (3PL) provider.

Staff can preview the delivery information, manage export drafts and view previous exports when needed.

This feature focuses on providing information for ad hoc printing-company deliveries and does not cover batch delivery planning or direct driver dispatching.

**2. Business Problem**

Currently, the 3PL receives photographs of picking slips from OVOL and manually enters the delivery information into a spreadsheet.

This takes up time and may lead to incorrect or missing delivery information.

Generating an Excel spreadsheet directly from verified delivery records can reduce manual work and improve delivery coordination.

**3. Objective**

- Automatically generate Excel spreadsheets from verified delivery records.
- Reduce manual data entry for the 3PL.
- Ensure required delivery information is included in the spreadsheet.
- Allow staff to manage export drafts and previous exports.
- Improve the transfer of delivery information between OVOL and the 3PL.

**4. Actors**

Primary Actor:

- OVOL warehouse staff

Supporting Actor:

- 3PL coordinator

Supporting System Features:

- AI Extraction and Verification
- Special Handling Management
- Delivery Record Management

**5. Trigger**

Warehouse staff opens the 3PL Export page when verified delivery records are ready to be prepared for the 3PL provider.

**6. Preconditions**

- Warehouse staff must have access to the system.
- Verified delivery records must be available.
- Required delivery information must have been checked.
- Special-handling information must have been reviewed.
- An export draft must exist before it can be edited or deleted.

**7. Postconditions**

- Selected delivery records are successfully exported into an Excel spreadsheet.
- Staff can download and share the generated spreadsheet with the 3PL.
- The export information is saved in the export history.
- Successfully included delivery records are marked as Exported.
- Failed exports do not incorrectly update delivery record statuses.

**8. Main Flow**

1. Staff opens the 3PL Export page.
2. The system displays verified delivery records that are ready for export.
3. Staff selects one or more delivery records.
4. Staff clicks Create Export.
5. The system generates a spreadsheet preview.
6. Staff reviews the delivery information and special-handling details.
7. Staff adds or removes delivery records if necessary.
8. Staff clicks Generate Excel.
9. The system checks that all selected records are still verified.
10. The system generates an Excel spreadsheet.
11. The system saves the export information in the export history.
12. The selected delivery records are marked as Exported.
13. Staff downloads and shares the spreadsheet with the 3PL provider.

**9. Alternative Flows**

### A1 - Search and Filter Delivery Records

1. Staff searches for delivery records using the DO number or customer name.
2. Staff selects the relevant filters if necessary.
3. The system displays matching verified delivery records.
4. Staff selects the required records for export.

### A2 - Save Export Draft

1. Staff selects delivery records for export.
2. Staff clicks Save Draft.
3. The system saves the selected records as an export draft.
4. Staff can return to complete the export later.

### A3 - Edit Export Draft

1. Staff opens an existing export draft.
2. Staff adds or removes eligible verified delivery records.
3. Staff clicks Save Changes.
4. The system updates the export draft.

### A4 - View Export History

1. Staff opens the Export History page.
2. The system displays previously generated exports.
3. Staff selects an existing export.
4. The system displays the export details and included delivery records.
5. Staff downloads the previously generated spreadsheet if needed.

### A5 - Delete Export Draft

1. Staff selects an export draft that has not been generated.
2. Staff clicks Delete.
3. The system asks staff to confirm the deletion.
4. Staff confirms the deletion.
5. The export draft is removed without deleting any delivery records.

## 10. Exception Flows

### E1 - No Delivery Records Selected

If staff attempts to create an export without selecting any delivery records, the system displays a message asking staff to select at least one verified record.

### E2 - Unverified Delivery Records

If a selected delivery record has not been verified or requires verification again, the system prevents it from being exported.

### E3 - Missing Required Information

If required delivery information is missing, the system highlights the affected record and asks staff to correct it before exporting.

Pallet quantity can remain blank if unavailable.

### E4 - Excel Generation Failure

If the system fails to generate the Excel spreadsheet, an error message is displayed and staff can try again.

Delivery records are not marked as Exported until the file is successfully generated.

### E5 - Previously Exported Record

If a delivery record has already been exported, the system displays a warning to prevent accidental duplicate delivery instructions.

If an exported record requires correction, it must be updated and verified again before a corrected export is generated.

** 11. CRUD Operations**

- **Create:** Create a new export draft using verified delivery records.
- **Retrieve:** View export drafts, spreadsheet previews and export history.
- **Update:** Add or remove delivery records from an existing export draft.
- **Delete:** Remove export drafts that have not been generated.

**12. Export Information**

Each Excel spreadsheet contains the following information:

- Delivery Order (DO) number
- Customer name
- Delivery address
- Total order weight
- Pallet quantity (if available)
- Delivery remarks
- Whether it is an S&D order
- Special-handling information
- Relevant delivery restrictions

Each export history record contains:

- Export ID
- File name
- Export date and time
- Included delivery records
- Generated spreadsheet file

**13. Business Rules**

- Only verified delivery records can be exported.
- Required delivery information must be included in the spreadsheet.
- Special-handling information and important delivery remarks must be preserved.
- Pallet quantity can be left blank if unavailable.
- Export drafts can be edited or deleted before generation.
- Previously generated exports must be preserved for future reference.
- Edited delivery records must be verified again before export.
- Delivery records are only marked as Exported after successful Excel generation.
- Exported status does not mean that the 3PL has received the spreadsheet or completed the delivery.
- Generating one spreadsheet containing multiple ad hoc orders does not include batch delivery planning.

**14. User Journey**

1. Staff opens the 3PL Export page.
2. Staff views available verified delivery records.
3. Staff selects the records needed for export.
4. The system displays a spreadsheet preview.
5. Staff checks and confirms the delivery information.
6. The system generates an Excel spreadsheet.
7. Staff downloads and shares the spreadsheet with the 3PL.
8. The 3PL uses the information for delivery coordination without manually retyping the picking slips.

**15. Expected Benefits**

- Reduced manual spreadsheet entry for the 3PL.
- Faster transfer of delivery information.
- Fewer mistakes in exported delivery details.
- Easier access to previous exports.
- Improved communication between OVOL and the 3PL.
- More efficient delivery coordination.
