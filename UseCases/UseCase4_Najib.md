# UC04 — AI Picking Slip Extraction & Sorting

## 1. Project Information

- Project Name: OVOL Smart Operations Management System
- Student Name: Najib
- Use Case ID: UC04
- Feature: AI Picking Slip Extraction & Sorting
- Problem Statement: PS 9B — Delivery Note Photos to 3PL

## 2. Problem Description

OVOL warehouse staff currently photograph system-generated picking slips and send them to a third-party logistics provider.

The logistics provider manually enters the delivery information from these photographs into a spreadsheet before dispatching drivers.

This process involves repeated manual data entry, takes additional time and may result in inaccurate delivery information or overlooked delivery instructions.

Special items such as foam boards, PVC and rolls may also require additional attention during delivery preparation.

## 3. Proposed Solution

Develop an AI-assisted document extraction and sorting system that reads OVOL's picking slips and converts the relevant delivery information into structured digital fields.

The system identifies special items and important delivery remarks, while allowing warehouse staff to review and correct extracted information before confirming the delivery record.

Verified information is then passed to UC05 for delivery record management and Excel export.

## 4. Objectives

- Reduce manual transcription of picking slip information.
- Automatically extract relevant delivery information.
- Organise extracted information into structured fields.
- Identify special items and important delivery instructions.
- Improve the accuracy of delivery information through staff verification.
- Prepare verified delivery information for digital export to the 3PL provider.

## 5. Actors

**Primary Actor:**
- Warehouse staff

**Supporting Actors:**
- Administrator
- AI-assisted document extraction system
- Delivery database
- Delivery Records & Export Management module

## 6. Preconditions

- The warehouse staff member is logged in.
- The staff member has permission to access delivery functions.
- A supported picking slip document is available.
- The extraction system is available.

## 7. Trigger

Warehouse staff receive a picking slip that needs to be processed for delivery coordination.

## 8. Main Flow

1. The warehouse staff member opens the AI Extraction page.
2. The staff member selects Upload Picking Slip.
3. The staff member selects the original picking slip file.
4. The system validates the file.
5. The system displays a preview of the original document.
6. The staff member confirms the upload.
7. The system extracts relevant delivery information.
8. The extracted information is sorted into appropriate fields.
9. The system identifies the customer name, delivery address, DO number, total weight, pallet quantity where available and delivery remarks.
10. If the delivery address is unavailable, the system uses the customer account address where available and indicates that a fallback address was used.
11. The system checks stock descriptions for special items such as foam boards, PVC and rolls.
12. The system highlights important delivery instructions and restrictions found in the original remarks.
13. The system identifies the S&D order indication where available.
14. The system displays the original picking slip alongside the extracted information.
15. The staff member reviews the extracted information and special-handling flags.
16. The staff member corrects any inaccurate or missing information using the original document.
17. The system validates the reviewed information and checks for duplicate DO numbers.
18. The staff member selects Confirm and Verify.
19. The system saves the verified information.
20. The delivery record becomes available in UC05.

## 9. Alternative Flows

### A1 — Save Extraction Draft

1. The staff member reviews the extracted information.
2. The staff member selects Save Draft before verification.
3. The system saves the incomplete extraction record.
4. The staff member can return later to complete verification.

### A2 — View Existing Extraction

1. The staff member opens the extraction record list.
2. The staff member searches by file name, DO number, customer name or status.
3. The system displays matching extraction records.
4. The staff member selects a record to view the original document and extracted information.

### A3 — Correct Extracted Information

1. The staff member identifies an inaccurate field.
2. The staff member compares it with the original picking slip.
3. The staff member enters the correct information.
4. The system validates and saves the correction.

### A4 — Review Special Handling

1. The system displays suggested special-handling flags.
2. The staff member reviews the stock descriptions and original remarks.
3. The staff member adds, edits or removes incorrect flags.
4. The staff member confirms the final handling information.
5. The system saves the confirmed information.

### A5 — Re-verify Edited Delivery Record

1. The system receives a delivery record marked Pending Review from UC05.
2. The staff member opens the record.
3. The staff member reviews the updated information.
4. The staff member checks the original document or other confirmed source information.
5. The staff member confirms the verification.
6. The record returns to UC05 with its updated verification status.

### A6 — Delete Extraction Draft

1. The staff member selects an eligible extraction draft.
2. The staff member selects Delete.
3. The system displays a confirmation message.
4. The staff member confirms deletion.
5. The system removes the eligible draft.

## 10. Exception Flows

- Unsupported file format: Reject the file and display the supported formats.
- Empty or unreadable file: Request a replacement document.
- Extraction failure: Allow extraction to be retried or information to be entered manually from the original picking slip.
- Missing delivery address: Use the customer account address if available and indicate the fallback.
- Both addresses unavailable: Flag the record for staff review and prevent verification.
- Missing required information: Highlight incomplete fields and prevent verification.
- Missing pallet quantity: Allow the field to remain blank when unavailable.
- Duplicate DO number: Warn the staff member and request review of the existing record.
- Unclear stock description: Flag the information for manual special-handling review.
- Invalid numeric information: Prevent verification until corrected.
- Restricted deletion: Prevent deletion of source documents or records needed for verified or exported delivery history.

## 11. Postconditions

- Relevant delivery information is extracted and stored in structured fields.
- Special items and delivery restrictions are identified and reviewed.
- Warehouse staff have verified the required information.
- Verified delivery records become available in UC05.
- Incomplete extraction records remain saved as drafts.
- Original picking slips are retained for reference.

## 12. CRUD Operations

| Operation | Function |
|---|---|
| Create | Upload picking slips and create extraction drafts |
| Retrieve | View original documents and extracted information |
| Update | Correct extracted fields and special-handling information |
| Delete | Delete eligible extraction drafts |

## 13. Data Requirements

Picking slip information:

- Picking slip ID
- File name
- Original document
- Upload date and time
- Uploaded by
- Extraction status

Extracted delivery information:

- Delivery Order (DO) number
- Customer name
- Customer account address, where available
- Delivery address
- Total order weight
- Weight unit
- Pallet quantity, where available
- Delivery remarks
- Stock descriptions
- S&D order indication
- Special-handling flags
- Verification status
- Verified by
- Verification date and time

## 14. Business Rules and Validation

- The original picking slip must be preserved.
- TXT picking slips are the preferred input where available.
- Extracted information must be reviewed before verification.
- The specified delivery address takes priority over the customer account address.
- The customer account address may be used when the delivery address is unavailable.
- Missing information must not be invented.
- Pallet quantity is optional when unavailable.
- Special items must be identified using available stock descriptions.
- Original delivery remarks must be preserved.
- Special-handling suggestions require staff confirmation.
- The system must not invent vehicle restrictions or handling thresholds.
- Duplicate DO numbers must be reviewed.
- Only verified delivery records can proceed to final export.

## 15. System Integration and Proposed Prototype Screens

UC01 provides authenticated access to the delivery module.

UC04 processes picking slips, extracts and sorts their information, and passes verified delivery records to UC05.

UC04 also receives edited delivery records from UC05 when re-verification is required.

The shared operations dashboard displays relevant extraction and verification statuses.

Proposed screens:

1. AI Extraction Dashboard
2. Upload Picking Slip
3. Picking Slip Preview
4. Extraction Processing
5. Extracted Information Review
6. Special-Handling Review
7. Extraction Draft List
8. Edit Extracted Information
9. Verification Confirmation
10. Re-verification Page
11. Delete Draft Confirmation
12. Extraction and Validation Error States
