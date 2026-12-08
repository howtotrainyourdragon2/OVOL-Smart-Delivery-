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

### Scenario: Create and Manage Purchasing Document Record

1. Purchasing staff open Purchasing Documents.
2. The system displays existing purchasing records.
3. The staff member selects New Purchasing Record or opens an existing record.
4. For a new record, the staff member enters the relevant purchasing reference.
5. During the initial setup, the staff member uploads the Re-order Excel file, Purchase Order PDF and Supplier Sales Confirmation.
6. For subsequent updates, the staff member only needs to upload the new Purchase Order PDF.
7. If the existing Re-order Excel file or Supplier Sales Confirmation has been updated, the staff member may re-upload the revised document.
8. The system validates the uploaded documents and associates them with the correct purchasing record.
9. The system extracts relevant information from all three document types using Excel processing and AI-assisted extraction.
10. The extracted information is combined and organised into one structured purchasing record.
11. The system displays the original documents alongside the extracted information.
12. The staff member reviews the extracted information and corrects any inaccurate or missing values.
13. The staff member confirms the latest approved PO revision.
14. The system validates the corrected information and preserves previous document versions.
15. The staff member confirms the purchasing record.
16. The system saves the record and marks it as Verified / Ready for Comparison.
17. The verified purchasing information becomes available to Wei Xiang's Automated Purchasing Comparison System (UC03).

## 9. Alternative Flow

1. The staff member saves an incomplete purchasing record as a draft.
2. The staff member manually enters information that could not be extracted.
3. The staff member retries document extraction.
4. The staff member searches or filters existing purchasing records.

## 10. Exception Flow

1. **Unsupported file format:** The system rejects the file and displays supported formats.
2. **Unreadable document:** The system rejects the document and requests a clearer replacement.
3. **Missing purchasing information:** The system highlights missing fields and prevents verification.
4. **Missing required document:** The record remains incomplete and cannot be submitted for comparison.
5. **Extraction failure:** The system allows the staff member to retry extraction or enter information manually.
6. **Duplicate PO number:** The system warns the staff member and displays the existing purchasing record.
7. **Mismatched documents:** The system alerts the staff member when documents do not match the purchasing reference.
8. **Unconfirmed PO version:** The system prevents the record from being marked Ready for Comparison.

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
