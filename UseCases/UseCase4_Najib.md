# UC04 - AI Picking Slip Extraction & Sorting

## Project Information

- Company: OVOL Singapore
- Project: OVOL Smart Warehouse & Delivery Management System
- Member: Najib
- Problem Statement: PS 9B - Delivery Note Photos to 3PL

## 1. Description

The AI Picking Slip Extraction & Sorting System allows
warehouse staff to upload system-generated picking slips
and automatically extract relevant delivery information.

The extracted information is organised into structured
delivery fields.

Staff can review, correct and verify the information
before submitting it to the Delivery Records &
Export Management System.

## 2. Business Problem

OVOL warehouse staff currently photograph picking slips
and send the photographs to the third-party logistics
provider (3PL).

The 3PL manually enters the delivery information into
Excel spreadsheets for job coordination and driver dispatch.

This process requires additional manual work and may
result in inaccurate or missing delivery information.

## 3. Objective

- Digitise warehouse picking slip information.
- Reduce manual transcription of delivery information.
- Extract relevant delivery fields automatically.
- Identify special items and delivery restrictions.
- Allow staff to review and correct extracted information.
- Provide verified delivery information for digital export.

## 4. Actors

Primary Actor:
- Warehouse Staff

Secondary Actor:
- Warehouse Supervisor

External Actor:
- Third-Party Logistics Provider (3PL)

Supporting System:
- Delivery Records & Export Management System

## 5. Trigger

Warehouse staff receive picking slips that need to
be converted into structured delivery information.

## 6. Preconditions

- The staff member is logged in.
- The staff member has access to Picking Slips.
- A picking slip is available for upload.
- The picking slip uses a supported file format.

## 7. Postconditions

- The picking slip is uploaded and stored.
- Relevant delivery information is extracted.
- Special items and delivery restrictions are identified.
- Extracted information is reviewed and verified.
- Verified delivery information is available to the
  Delivery Records & Export Management System.
- Picking slip processing history is retained.

## 8. Main Flow - Successful Picking Slip Extraction and Verification

1. The staff member opens Picking Slips.

2. The system displays existing picking slip records.

3. The staff member selects Upload Picking Slip.

4. The staff member selects a picking slip file.

5. The system validates and saves the uploaded file.

6. The staff member selects Start Extraction.

7. The system extracts relevant delivery information
   using AI.

8. The system organises the extracted information
   into structured delivery fields.

9. The system identifies special items and
   delivery instructions.

10. The system displays the original picking slip
    alongside the extracted information.

11. The staff member reviews the extracted information.

12. The staff member corrects any inaccurate fields
    and confirms the special-item indicators.

13. The system validates and saves the corrected information.

14. The staff member confirms verification.

15. The system marks the picking slip as Verified.

16. The staff member returns to Picking Slips and
    searches for the verified record.

17. The staff member deletes a separate unwanted draft
    picking slip after confirming the deletion.

18. The staff member selects the verified picking slip.

19. The staff member selects Submit Verified Information.

20. The system makes the verified information available
    to the Delivery Records & Export Management System.

## 9. Alternative and Exception Flows

### Alternative Flow 1 - Unsupported File Format

1. The staff member uploads an unsupported file.
2. The system displays an invalid file format message.
3. The system rejects the uploaded file.
4. The staff member selects a supported picking slip file.
5. The system validates and accepts the file.
6. The main flow continues.

### Alternative Flow 2 - Extraction Failure

1. The staff member starts the document extraction.
2. The system is unable to extract the required
   information from the picking slip.
3. The system displays an extraction failure message.
4. The staff member replaces the document with
   a clearer picking slip.
5. The staff member retries the extraction.
6. The system successfully extracts the information.
7. The main flow continues.

### Alternative Flow 3 - Missing Required Information

1. The staff member reviews the extracted delivery information.
2. A required field is missing or invalid.
3. The system highlights the affected field.
4. The system prevents verification.
5. The staff member checks the original picking slip
   and corrects the information.
6. The system validates the corrected information.
7. The main flow continues.

## 10. CRUD Operations

| Operation | Functionality |
|-----------|---------------|
| Create | Upload picking slips and create extraction records |
| Retrieve | View and search picking slips and extracted information |
| Update | Correct extracted fields and update verification status |
| Delete | Delete unwanted draft picking slip records |

## 11. Business Rules and Validation

- Picking slips must use supported file formats.
- Extracted information must be reviewed by warehouse staff.
- Delivery Order numbers must be recorded.
- Customer names and delivery addresses are required.
- Total order weight must be a valid positive number.
- Weight units must be clearly identified.
- Pallet quantity must be captured if available.
- Unavailable pallet quantity must not be treated as zero.
- Original delivery remarks must be preserved.
- Special items and delivery restrictions must be identified.
- S&D orders involving foam board, PVC or rolls
  must be flagged.
- Missing or unreadable information must not be invented.
- Unintended duplicate document uploads must be prevented.
- Only verified information can be submitted to
  the Delivery Records & Export Management System.
- Only unused draft picking slip records can be deleted.
- Source documents linked to delivery records must be retained.

## 12. Delivery Information

The system extracts:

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

Additional delivery information, where available:

- Requested delivery date
- Requested delivery time
- Urgent delivery instructions
- Vehicle-size restrictions
- Other delivery handling instructions

## 13. User Journey

| Stage | User Action | System Response |
|-------|-------------|-----------------|
| Create | Upload picking slip | Validate and save document |
| Extract | Start AI extraction | Extract delivery information |
| Review | View extracted fields | Display structured information |
| Update | Correct inaccurate fields | Validate and save corrections |
| Verify | Confirm reviewed information | Mark picking slip as Verified |
| Retrieve | Search picking slip records | Display existing records |
| Delete | Remove unwanted draft | Confirm and delete draft |
| Submit | Submit verified information | Make data available to Delivery Records |

## 14. Expected Benefits

- Reduced manual transcription of picking slips.
- Faster preparation of delivery information.
- Improved accuracy of extracted delivery fields.
- Better identification of special items.
- Reduced risk of missing delivery instructions.
- Easier digital information sharing with the 3PL.
