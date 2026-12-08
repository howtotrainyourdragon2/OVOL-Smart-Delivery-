# Use Case 04: AI Picking Slip Extraction & Sorting

## Project Information
- Company: OVOL Singapore
- Project: OVOL Smart Warehouse & Delivery Management System
- Member: Najib
- Problem Statement: PS 9B - Delivery Note Photos to 3PL

## 1. Description

The AI Picking Slip Extraction & Sorting System allows
warehouse staff to upload picking slips and automatically
extract relevant delivery information.

The extracted information is converted into structured
delivery fields, including customer details, delivery
instructions and special-item indicators.

Warehouse staff can review, correct and verify the extracted
information before submitting it to the Delivery Records
& Export Management System.

## 2. Business Problem

OVOL warehouse staff currently photograph system-generated
picking slips and send the photographs to the third-party
logistics provider (3PL).

The 3PL manually reads the photographs and enters the
required information into Excel spreadsheets for job
coordination and driver dispatch.

This process requires unnecessary manual data entry and
may result in missing or inaccurate delivery information.

## 3. Objective

- Digitise information from warehouse picking slips.
- Reduce manual transcription of delivery details.
- Extract relevant delivery information automatically.
- Identify special items and delivery restrictions.
- Allow warehouse staff to review extraction results.
- Provide verified delivery information for digital export.

## 4. Actors

Primary Actor:
- Warehouse Staff

Secondary Actors:
- Warehouse Supervisor
- System Administrator

External Actor:
- Third-Party Logistics Provider (3PL)

## 5. Trigger

Warehouse staff receive system-generated picking slips
that need to be processed into digital delivery information.

## 6. Preconditions

- Warehouse staff are logged in.
- The staff member has access to the picking slip module.
- A picking slip is available for upload.
- The document uses a supported file format.

## 7. Postconditions

- The uploaded picking slip is stored.
- Relevant delivery information is extracted and structured.
- Special items and delivery restrictions are identified.
- Extracted information is reviewed and verified.
- Verified information is available to Nazmi's Delivery
  Records & Export Management System.

## 8. Main Flow

### Scenario A: Upload Picking Slips

1. Warehouse staff open Picking Slips.
2. The system displays existing picking slip records.
3. The staff member selects Upload Picking Slip.
4. The staff member selects one or more picking slip files.
5. The system validates the uploaded files.
6. The uploaded files are saved as picking slip records.

### Scenario B: Extract and Sort Delivery Information

1. The staff member selects Start Extraction.
2. The system reads the uploaded picking slip.
3. The system extracts relevant delivery information using AI.
4. The extracted information is organised into delivery fields.
5. The system identifies the Delivery Order number,
   customer details and delivery address.
6. The system identifies the total order weight and pallet
   quantity where available.
7. The system extracts delivery remarks.
8. The system identifies special items and delivery restrictions.
9. The system displays the extracted information.

### Scenario C: Review and Verify Extraction

1. The staff member opens the extraction review page.
2. The system displays the original picking slip alongside
   the extracted information.
3. The staff member reviews the extracted fields.
4. The staff member corrects inaccurate or incomplete information.
5. The staff member confirms special-item indicators
   and delivery instructions.
6. The system validates the information.
7. The staff member confirms the verification.
8. The system marks the picking slip as Verified.
9. The verified information is made available to Nazmi's
   Delivery Records & Export Management System.

### Scenario D: Manage Picking Slip Records

1. The staff member opens Picking Slip History.
2. The system displays uploaded picking slips.
3. The staff member searches or filters the records.
4. The staff member selects a picking slip.
5. The system displays the source document and extraction details.
6. The staff member manages eligible draft or unverified records.

## 9. Alternative Flow

- The staff member uploads multiple picking slips.
- The staff member manually enters unreadable information.
- The staff member retries document extraction.
- The staff member saves an incomplete extraction as a draft.
- The staff member replaces an incorrect draft picking slip.
- The staff member filters records by processing status.

## 10. Exception Flow

- Unsupported file format:
  The system rejects the file and displays an error.

- Unclear or unreadable picking slip:
  The system requests a clearer file or manual correction.

- Missing required delivery information:
  The system highlights incomplete fields.

- Duplicate Delivery Order number:
  The system warns the staff member and checks whether
  the document is a duplicate or a valid related picking slip.

- Extraction failure:
  The system allows the staff member to retry or enter
  the information manually.

- Missing pallet quantity:
  The system marks the information as unavailable when
  it is not provided in the original document.

## 11. CRUD Operations

| Operation | Functionality |
|-----------|---------------|
| Create | Upload picking slips and create extraction records |
| Retrieve | View, search and filter picking slips and extraction history |
| Update | Correct extracted fields and manage verification status |
| Delete | Remove incorrect or unused draft picking slip records |

## 12. Business Rules and Validation

- Picking slips must use supported file formats.
- Extracted information must be checked by warehouse staff.
- Delivery Order numbers must be recorded.
- Customer names and delivery addresses must be provided
  before verification.
- Weight must be a valid numeric value with a clear unit.
- Pallet quantity must be captured if available.
- Missing pallet quantity must not be automatically recorded as zero.
- Original delivery remarks must be preserved.
- Special delivery restrictions must be clearly indicated.
- S&D orders involving foam board, PVC or rolls must be flagged.
- Unreadable information must not be invented.
- Only verified information can be transferred to
  the Delivery Records & Export Management System.
- Source documents linked to delivery records must be retained.

## 13. Delivery Information

Required information:

- Delivery Order (DO) number
- Customer name
- Delivery address
- Total order weight
- Pallet quantity, if available
- Delivery remarks
- Special-item or S&D indicator

Additional information where available:

- Requested delivery date
- Requested delivery time
- Urgent delivery instructions
- Vehicle-size restrictions
- Other delivery handling instructions

## 14. User Journey

| Stage | User Action | System Response |
|-------|-------------|-----------------|
| Upload | Select picking slip files | Validate and save documents |
| Extraction | Start document extraction | Read relevant delivery information |
| Sorting | Review structured delivery fields | Display extracted information |
| Correction | Correct inaccurate fields | Validate and save changes |
| Verification | Confirm delivery information | Mark picking slip as Verified |
| Handover | Submit verified information | Make data available to delivery records |
| History | View previously uploaded slips | Display extraction records |

## 15. Expected Benefits

- Reduced manual transcription of picking slips.
- Faster preparation of delivery information.
- Reduced risk of missing delivery instructions.
- Better identification of special items.
- Improved accuracy of structured delivery information.
- Easier digital information sharing with the 3PL.
