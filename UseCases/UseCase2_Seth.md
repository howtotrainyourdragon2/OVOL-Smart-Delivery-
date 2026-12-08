# UC02 — Purchasing Document Extraction & Management

## 1. Project Information

- Project Name: OVOL Smart Operations Management System
- Student Name: Seth
- Use Case ID: UC02
- Feature: Purchasing Document Extraction & Management
- Problem Statement: PS 9C — PO vs Supplier Pricing Cross-Check

## 2. Problem Description

OVOL's purchasing staff currently compare information across re-order Excel spreadsheets, PDF purchase orders and supplier sales confirmations manually.

These documents may contain different layouts and information, making the comparison process time-consuming and increasing the possibility of human error.

Before the documents can be compared, the information needs to be extracted, organised and associated with the correct purchase order.

## 3. Proposed Solution

Develop a purchasing document management system that allows staff to upload purchasing documents and automatically extract relevant information into a structured format.

Staff can review and correct extracted information, manage purchase order records and identify the latest approved purchase order before submitting the documents for automated comparison.

## 4. Objectives

- Reduce manual entry of purchasing information.
- Organise related purchasing documents in one location.
- Extract relevant product and purchase order details.
- Allow staff to review and correct extracted information.
- Ensure the correct document versions are used for comparison.
- Prepare structured information for UC03.

## 5. Actors

**Primary Actor:**
- Purchasing staff

**Supporting Actors:**
- Administrator
- Document extraction system
- Purchasing database
- PO Comparison & Discrepancy Management module

## 6. Preconditions

- The purchasing staff member is logged in.
- The staff member has permission to access purchasing functions.
- The required purchasing documents are available.
- A supported document format is used.

## 7. Trigger

Purchasing staff receive purchasing documents that need to be organised and checked against one another.

## 8. Main Flow

1. The purchasing staff member opens the Purchasing Documents page.
2. The staff member selects New Purchase Order Record.
3. The system displays a purchasing document upload page.
4. The staff member uploads the re-order Excel spreadsheet.
5. The staff member uploads the PDF purchase order.
6. The staff member uploads the supplier sales confirmation.
7. The system validates the documents.
8. The system extracts relevant information from the uploaded documents.
9. The extracted information is organised into structured fields and product line items.
10. The system displays the original documents alongside the extracted information.
11. The staff member reviews the extracted information.
12. The staff member corrects any inaccurate or missing information using the original documents.
13. The staff member identifies the latest approved purchase order.
14. The system associates all related documents with the same purchase order record.
15. The staff member confirms that the extracted information is ready for comparison.
16. The system saves the purchasing record.
17. The system marks the record as Ready for Comparison.
18. The staff member selects Start Comparison.
19. The structured purchasing information is passed to UC03.

## 9. Alternative Flows

### A1 — Save Incomplete Purchase Order

1. The staff member uploads only the documents currently available.
2. The staff member selects Save Draft.
3. The system saves the available documents and extracted information.
4. The record remains marked as Draft or Awaiting Documents.
5. The staff member completes the record when the remaining documents become available.

### A2 — View and Search Purchase Orders

1. The staff member opens the purchase order list.
2. The staff member searches by PO number, supplier or status.
3. The system displays matching records.
4. The staff member selects a record to view its documents and extracted information.

### A3 — Correct Extracted Information

1. The staff member selects a purchasing record.
2. The staff member selects Edit Extracted Information.
3. The staff member reviews the original document.
4. The staff member corrects the extracted value.
5. The system validates and saves the changes.

### A4 — Upload Revised Document

1. The staff member opens an existing purchase order record.
2. The staff member uploads a revised purchasing document.
3. The system extracts information from the revised document.
4. The staff member confirms its document version and approval status.
5. The previous document version is preserved.
6. Previous comparison results are marked as outdated.
7. The updated record is prepared for a new comparison.

### A5 — Delete Draft Record

1. The staff member selects an eligible draft record.
2. The staff member selects Delete.
3. The system displays a confirmation message.
4. The staff member confirms deletion.
5. The system removes the eligible draft record.

## 10. Exception Flows

- Unsupported file format: Reject the file and display supported formats.
- Empty or unreadable document: Notify the staff member and request a replacement file.
- Extraction failure: Allow extraction to be retried or information to be entered manually from the source document.
- Missing purchasing document: Save as a draft and prevent comparison.
- Duplicate purchase order: Warn the staff member and allow them to review the existing record.
- Incorrect extracted value: Highlight the field for staff review.
- Unconfirmed PO version: Prevent the record from being marked Ready for Comparison.
- Missing required information: Prevent final confirmation until the information is resolved.
- Restricted deletion: Prevent permanent deletion of records associated with completed comparisons.

## 11. Postconditions

- Purchasing documents are stored and linked to the appropriate purchase order.
- Relevant purchasing information is extracted into structured fields.
- Staff have reviewed the extracted information.
- The latest approved purchase order is identified.
- Completed purchasing records are available for UC03.
- Incomplete records remain saved as drafts.

## 12. CRUD Operations

| Operation | Function |
|---|---|
| Create | Create purchasing records and upload documents |
| Retrieve | View and search purchasing records and documents |
| Update | Correct extracted information and manage document versions |
| Delete | Delete eligible drafts or archive completed records |

## 13. Data Requirements

Purchase order information:

- Purchase order record ID
- PO number
- Supplier name or identifier
- Currency
- Delivery date
- Document version
- Approval status
- Processing status
- Created by
- Creation and update dates

Product line information:

- Product code, where available
- Product description
- Quantity
- Unit price
- Currency
- Delivery date, where applicable

Document information:

- Document ID
- Associated purchase order ID
- Document type
- File name
- Document version
- Upload date
- Original file
- Extracted information

## 14. Business Rules and Validation

- Purchasing documents must be linked to the correct purchase order.
- The latest approved purchase order must be identified before comparison.
- Original documents must be preserved for reference.
- Extracted information must be reviewed by purchasing staff.
- The system must not invent missing document information.
- Numeric fields must contain valid numeric values.
- Quantities and prices must follow the applicable purchasing document requirements.
- Dates and currencies must use consistent formats.
- Correcting extraction errors must not alter the original source document.
- Changes to documents must invalidate outdated comparison results.
- Only complete and reviewed purchasing records can proceed to comparison.

## 15. System Integration and Proposed Prototype Screens

UC01 provides authenticated purchasing staff access to this feature.

UC02 receives the purchasing documents, extracts and organises their information, and passes the reviewed information to UC03.

This feature is responsible for document extraction and management, not for determining whether purchasing information matches.

Proposed screens:

1. Purchasing Documents Dashboard
2. Purchase Order Record List
3. Create Purchase Order Record
4. Upload Purchasing Documents
5. Extraction Processing
6. Extracted Information Review
7. Purchase Order Details
8. Edit Extracted Information
9. Document Version History
10. Ready for Comparison
11. Delete Draft Confirmation
12. Validation and Extraction Error States
