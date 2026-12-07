# UC02 - AI Extraction and Verification

## Student Information

- Name: Najib
- Company: OVOL
- Problem Statement: PS 9B
- Feature: AI Extraction and Verification

## 1. Description

The AI Extraction and Verification feature automatically extracts delivery information from uploaded picking slips.

Warehouse staff can review the extracted information, make corrections and verify the details before they are saved as delivery records.

This feature focuses on ad hoc deliveries to printing companies and does not cover batch deliveries.

## 2. Business Problem

Currently, the 3PL manually enters delivery information from photographs of picking slips into a spreadsheet.

This process takes time and may lead to mistakes in customer names, delivery addresses, order weights and delivery instructions.

Some picking slips also have a blank delivery address, which requires staff to use the customer's account address instead.

## 3. Objective

- Automatically extract delivery information from picking slips.
- Reduce repetitive manual data entry.
- Identify missing or incorrect delivery information.
- Allow staff to review and correct extracted information.
- Improve the accuracy of delivery records before export.

## 4. Actors

Primary Actor:

- OVOL warehouse staff

Supporting Actor:

- 3PL coordinator

Supporting System Features:

- Picking Slip Management
- Special Handling Management
- Delivery Record Management
- 3PL Export Management

## 5. Trigger

Warehouse staff selects an uploaded picking slip and clicks Extract Information or opens an existing delivery record that requires verification again.

## 6. Preconditions

- Warehouse staff must have access to the system.
- A valid picking slip must be available for extraction.
- The original picking slip must be accessible for verification.
- An existing delivery record must be available if staff is performing re-verification.

## 7. Postconditions

- Delivery information is successfully extracted.
- Extracted information is available for staff review.
- Incorrect information can be corrected and saved.
- Verified delivery information is passed to Delivery Record Management.
- Unverified records remain Pending Review and cannot be exported.

## 8. Main Flow

1. Staff selects an uploaded picking slip.
2. Staff clicks Extract Information.
3. The system automatically extracts the required delivery information.
4. The system checks whether a separate delivery address is available.
5. If the delivery address is blank, the system uses the customer's account address if available.
6. The system displays the original picking slip and extracted information.
7. Staff checks and corrects any inaccurate information.
8. Staff reviews special items and delivery restrictions through Special Handling Management.
9. Staff returns to the verification page.
10. Staff clicks Confirm and Verify.
11. The system validates the delivery information.
12. The verified information is saved through Delivery Record Management.
13. The system displays a successful verification message.

## 9. Alternative Flows

### A1 - Save Draft

1. Staff reviews the extracted information.
2. Staff clicks Save Draft instead of confirming it.
3. The system saves the information as Pending Review.
4. Staff can return to complete the verification later.

### A2 - Re-extract Information

1. Staff selects an existing extraction draft.
2. Staff clicks Re-extract Information.
3. The system asks staff to confirm the action.
4. The system extracts the information again from the original picking slip.
5. Staff reviews the updated information.

### A3 - Re-verify Delivery Record

1. Staff opens an edited delivery record that requires verification.
2. The system displays the updated delivery information.
3. Staff checks the information and relevant handling flags.
4. Staff clicks Confirm and Verify.
5. The system updates the existing record to Verified.

### A4 - Delete Extraction Draft

1. Staff selects an eligible unverified extraction draft.
2. Staff clicks Delete.
3. The system asks staff to confirm the deletion.
4. Staff confirms the deletion.
5. The extraction draft is removed without deleting the original picking slip.

## 10. Exception Flows

### E1 - Extraction Failure

If the system cannot extract the information successfully, an error message is displayed. Staff can retry the extraction or manually correct the required information using the original picking slip.

### E2 - Missing Delivery Address

If the delivery address is blank, the customer's account address is used if available.

If both addresses are missing, staff must provide and verify the correct delivery address before confirming the record.

### E3 - Missing or Invalid Information

If required information is missing or invalid, the system highlights the affected fields and prevents verification until they are corrected.

### E4 - Duplicate DO Number

If the extracted DO number already exists, the system displays a warning and allows staff to review the existing record instead of creating a duplicate.

### E5 - Unresolved Special Handling

If special-handling information has not been confirmed, the system allows staff to save the record as Pending Review until the information has been checked.

## 11. CRUD Operations

- *Create:* Generate a new extraction draft.
- *Retrieve:* View extracted information and the original picking slip.
- *Update:* Correct or update extracted delivery information.
- *Delete:* Remove eligible unverified extraction drafts.

## 12. Delivery Information

The system extracts or prepares the following information:

- Delivery Order (DO) number
- Customer name
- Customer account address
- Delivery address
- Total order weight
- Pallet quantity (if available)
- Delivery remarks
- Stock descriptions
- Item dimensions (if available)
- Whether it is an S&D order
- Special-handling information
- Verification status

## 13. Business Rules

- The system should extract information from the original TXT picking slip when available.
- The specified delivery address must be used when provided.
- If the delivery address is missing, the customer's account address should be used if available.
- Missing information must not be guessed or automatically invented.
- Pallet quantity can be left blank if unavailable.
- Staff must review and verify extracted information.
- Special-handling information must be checked before final verification.
- Verified information is passed to Delivery Record Management.
- Only verified delivery records can be exported to the 3PL.
- Edited delivery records must be verified again before export.

## 14. User Journey

1. Staff selects an uploaded picking slip.
2. The system automatically extracts delivery information.
3. Staff compares the extracted information with the original document.
4. Staff corrects any inaccurate information.
5. Staff reviews special items and delivery restrictions.
6. The system validates the information.
7. Staff confirms the delivery information.
8. The verified record becomes available in Delivery Record Management.

## 15. Expected Benefits

- Reduced manual data entry.
- Faster processing of picking slips.
- Improved accuracy of delivery information.
- Reduced risk of incorrect delivery addresses.
- Easier preparation of verified delivery records for the 3PL
