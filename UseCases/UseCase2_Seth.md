# Use Case 02: Purchasing Document Extraction & Management

## Project Information
- Company: OVOL Singapore
- Project: OVOL Smart Warehouse & Delivery Management System
- Member: Seth
- Problem Statement: PS 9C - PO vs Supplier Pricing Cross-Check

## 1. Description

The Purchasing Document Extraction & Management System
allows purchasing staff to upload purchasing documents and
convert their contents into structured purchasing information.

The system processes three main document types:
the Re-order Excel file, Purchase Order (PO) and Supplier
Sales Confirmation (SC).

Staff can review, correct and verify the extracted information
before submitting it to the Automated Purchasing Comparison
System.

## 2. Business Problem

OVOL purchasing staff currently compare information from
Re-order Excel files, Purchase Orders and Supplier Sales
Confirmations manually.

These documents contain information in different formats,
making it time-consuming to locate and prepare the relevant
information for comparison.

Manual processing may also introduce human errors or cause
important purchasing information to be overlooked.

## 3. Objective

- Reduce manual purchasing document processing.
- Extract relevant information from different document formats.
- Convert purchasing information into structured fields.
- Organise related documents into purchasing records.
- Allow staff to review and correct extraction errors.
- Provide verified purchasing information for automated comparison.

## 4. Actors

Primary Actor:
- Purchasing Staff

Secondary Actors:
- Purchasing Manager
- System Administrator

External Actors:
- Supplier providing the Sales Confirmation

## 5. Trigger

Purchasing staff receive or prepare purchasing documents
that need to be processed and compared.

## 6. Preconditions

- The purchasing staff member is logged in.
- The staff member has access to the purchasing module.
- Purchasing documents are available for upload.
- Uploaded documents use supported file formats.

## 7. Postconditions

- Purchasing documents are stored and organised.
- Extracted information is saved into structured fields.
- Staff have reviewed and verified the extracted information.
- Verified purchasing information is available to the
  Automated Purchasing Comparison System.
- Document processing history is retained.

## 8. Main Flow

### Scenario A: Create Purchasing Document Record

1. Purchasing staff open Purchasing Documents.
2. The system displays existing purchasing records.
3. The staff member selects New Purchasing Record.
4. The staff member enters the relevant purchasing reference.
5. The staff member uploads the Re-order Excel file.
6. The staff member uploads the Purchase Order PDF.
7. The staff member uploads the Supplier Sales Confirmation.
8. The system validates the uploaded files.
9. The documents are grouped under the purchasing record.

### Scenario B: Extract Purchasing Information

1. The staff member selects Extract Information.
2. The system reads the uploaded documents.
3. Excel processing and AI-assisted extraction are used
   according to the document format.
4. The system identifies relevant purchasing information.
5. The extracted information is organised into structured fields.
6. The system displays the original documents alongside
   the extracted information.
7. Missing or unreadable information is highlighted.

### Scenario C: Review and Verify Information

1. The staff member reviews the extracted information.
2. The staff member compares the fields with the original documents.
3. The staff member corrects inaccurate or incomplete fields.
4. The staff member confirms the latest approved PO revision.
5. The system validates the corrected information.
6. The staff member confirms the verification.
7. The system marks the purchasing record as Verified.
8. The verified purchasing information becomes available to
   Wei Xiang's Automated Purchasing Comparison System.

### Scenario D: Manage Purchasing Documents

1. The staff member opens the purchasing document history.
2. The system displays existing document records.
3. The staff member searches or filters the records.
4. The staff member selects a purchasing record.
5. The system displays its documents and extracted information.
6. The staff member manages eligible draft records or uploads
   a revised document when necessary.

## 9. Alternative Flow

- The staff member saves an incomplete purchasing record as a draft.
- The staff member manually enters information that could not
  be extracted.
- The staff member replaces an incorrect uploaded document.
- The staff member reprocesses a document.
- The staff member uploads a revised Purchase Order.
- The staff member filters records by extraction or verification status.

## 10. Exception Flow

- Unsupported file format:
  The system rejects the file and displays supported formats.

- Unreadable document:
  The system requests a clearer document or manual input.

- Missing purchasing information:
  The system highlights the missing fields.

- Missing required document:
  The record remains incomplete and cannot be submitted
  for comparison.

- Extraction failure:
  The system allows the staff member to retry or enter
  information manually.

- Duplicate document:
  The system warns the staff member before proceeding.

## 11. CRUD Operations

| Operation | Functionality |
|-----------|---------------|
| Create | Create purchasing records and upload documents |
| Retrieve | View, search and filter purchasing documents and extracted information |
| Update | Correct extracted information, replace draft documents and manage revisions |
| Delete | Remove incorrect or unused draft purchasing records |

## 12. Business Rules and Validation

- Documents must use supported file formats.
- Related documents must belong to the same purchasing case.
- Each document's source must be identifiable.
- Required purchasing fields must be reviewed before verification.
- Quantities and unit prices must contain valid numeric values.
- Product descriptions and specifications must be preserved.
- Missing information must be clearly indicated.
- Missing values must not be automatically invented.
- The latest approved PO revision must be identified by
  authorised purchasing staff.
- Verified information must be submitted for comparison.
- Document verification does not mean that the purchasing
  information matches across all three documents.
- Documents linked to completed comparisons must be retained.

## 13. Purchasing Information

The system extracts relevant information where available,
including:

- Purchase Order number
- Supplier name
- Product code
- Product description
- Product specifications
- Order quantity
- Unit of measurement
- Unit price
- Currency
- Delivery date
- Total amount
- Document reference
- PO revision information

## 14. User Journey

| Stage | User Action | System Response |
|-------|-------------|-----------------|
| Create Record | Start a purchasing record | Display document upload options |
| Upload | Upload three purchasing documents | Validate and organise files |
| Extraction | Start document processing | Extract and structure information |
| Review | Inspect extracted information | Highlight missing or uncertain fields |
| Correction | Correct inaccurate information | Validate and save changes |
| Verification | Confirm reviewed information | Mark record as Verified |
| Handover | Submit verified information | Make data available for comparison |

## 15. Expected Benefits

- Reduced manual preparation of purchasing information.
- Faster processing of purchasing documents.
- Improved organisation of purchasing records.
- Reduced data entry errors.
- Easier verification of document contents.
- Structured information for automated purchasing comparison. **
