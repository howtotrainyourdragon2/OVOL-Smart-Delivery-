# Use Case 03: Automated Purchasing Comparison & Exception Management

## Project Information
- Company: OVOL Singapore
- Project: OVOL Smart Warehouse & Delivery Management System
- Member: Wei Xiang
- Problem Statement: PS 9C - PO vs Supplier Pricing Cross-Check

## 1. Description

The Automated Purchasing Comparison & Exception Management
System receives verified purchasing information from the
Purchasing Document Extraction & Management System.

The system automatically cross-references information from
the Re-order Excel file, Purchase Order and Supplier Sales
Confirmation.

It identifies discrepancies, generates exception reports
and allows purchasing staff to review and manage exceptions
before purchasing processes continue.

## 2. Business Problem

OVOL purchasing staff currently compare purchasing documents
manually to identify differences in product information,
prices, quantities and delivery details.

This process can be time-consuming, especially when
documents contain multiple products.

Important discrepancies may be overlooked, resulting in
incorrect purchasing quantities, prices or delivery arrangements.

## 3. Objective

- Automate the comparison of purchasing information.
- Identify mismatches between related purchasing documents.
- Use the latest approved PO as the authoritative
  purchasing document.
- Generate clear exception reports.
- Allow purchasing staff to review and resolve discrepancies.
- Maintain a history of purchasing comparisons.

## 4. Actors

Primary Actor:
- Purchasing Staff

Secondary Actors:
- Authorised Purchasing Approver
- System Administrator

External Actors:
- Supplier providing clarification or revised confirmation

## 5. Trigger

Purchasing staff receive verified purchasing information
from Seth's Purchasing Document Extraction & Management System
and want to perform a comparison.

## 6. Preconditions

- Purchasing staff are logged in.
- The staff member has access to the comparison module.
- The three purchasing documents have been processed.
- Extracted purchasing information has been verified.
- The latest approved PO revision has been identified.

## 7. Postconditions

- A purchasing comparison record is created.
- Matching and mismatching information is identified.
- Detected discrepancies are recorded.
- An exception report is generated.
- Purchasing staff can review and manage exceptions.
- Comparison results and review history are saved.

## 8. Main Flow

### Scenario A: Create Purchasing Comparison

1. Purchasing staff open Document Comparison.
2. The system displays available verified purchasing records.
3. The staff member selects a purchasing record.
4. The system retrieves the structured information from
   the three purchasing documents.
5. The system identifies the latest approved PO revision.
6. The staff member selects Run Comparison.

### Scenario B: Perform Automated Comparison

1. The system identifies corresponding products across
   the purchasing documents.
2. The system compares the Re-order Excel information
   against the approved PO where corresponding fields exist.
3. The system compares the Supplier Sales Confirmation
   against the approved PO.
4. The system checks quantities, unit prices, currency,
   delivery dates and product information.
5. The system identifies missing or additional products.
6. The system highlights matching and mismatching fields.
7. Detected discrepancies are saved as exception records.
8. The system displays the comparison results.

### Scenario C: Review Purchasing Exceptions

1. The staff member opens the exception report.
2. The system displays all identified discrepancies.
3. The staff member selects an exception.
4. The system displays the original and conflicting values.
5. The staff member investigates the discrepancy.
6. The staff member records an explanation or proposed
   corrective action.
7. The exception is referred to an authorised purchasing
   approver when required.
8. The exception status is updated.
9. Revised documents are requested when necessary.

### Scenario D: Recompare and Validate

1. Purchasing staff obtain corrected or revised documents.
2. The revised documents are processed through Seth's system.
3. The staff member runs a new comparison.
4. The system checks the latest verified document information.
5. The system retains the previous comparison history.
6. If no discrepancies remain, the comparison is marked
   as having passed validation.
7. Authorised purchasing staff confirm the results.

### Scenario E: Generate Exception Report

1. The staff member selects a completed comparison.
2. The system prepares the comparison summary.
3. The report displays matching information and discrepancies.
4. The report includes review notes and exception statuses.
5. The staff member previews the report.
6. The staff member downloads the exception report.
7. The system records the generated report.

## 9. Alternative Flow

- No discrepancies are detected and the comparison passes validation.
- Purchasing staff filter exceptions by mismatch type.
- Purchasing staff save a comparison review before completing it.
- Purchasing staff request a revised Supplier Sales Confirmation.
- Purchasing staff perform another comparison using a revised PO.
- Purchasing staff retrieve previous comparison results.

## 10. Exception Flow

- Unverified purchasing information:
  The system prevents comparison and requests verification.

- Missing required document:
  The system prevents the comparison from proceeding.

- Product cannot be matched:
  The system flags the item for manual review.

- Missing comparison information:
  The system marks the field as requiring review rather
  than treating it as a match.

- Incorrect PO revision:
  The system requests confirmation of the latest approved PO.

- Report generation failure:
  The system displays an error and allows the staff member
  to retry.

## 11. CRUD Operations

| Operation | Functionality |
|-----------|---------------|
| Create | Create comparison records and exception cases |
| Retrieve | View comparison results, exception reports and history |
| Update | Update exception notes, corrective actions and review statuses |
| Delete | Remove unused draft comparisons or invalid draft exception records |

Finalised comparison and approval history must be retained.

## 12. Business Rules and Validation

- The Re-order Excel file is treated as the purchasing demand source.
- The latest approved PO revision is the authoritative
  purchasing document.
- The Supplier Sales Confirmation must be compared against
  the approved PO.
- Any unit price mismatch must be flagged.
- Any quantity mismatch must be flagged.
- Currency mismatches must be flagged.
- Delivery date discrepancies must be flagged.
- Missing or additional products must be flagged.
- Products must be matched using reliable product identifiers
  or specifications.
- Unresolved exceptions require purchasing review.
- Approval notes alone must not change mismatching values
  into matching values.
- Revised purchasing information must be revalidated.
- Only authorised purchasing staff can approve reviews.
- The system does not automatically create Purchase Orders
  in OVOL's existing ERP.

## 13. Exception Types

- Unit Price Mismatch
- Quantity Mismatch
- Currency Mismatch
- Delivery Date Mismatch
- Missing Product
- Additional Product
- Product Information Mismatch
- Missing or Unverified Information

## 14. User Journey

| Stage | User Action | System Response |
|-------|-------------|-----------------|
| Selection | Select verified purchasing record | Retrieve purchasing information |
| Comparison | Run automated comparison | Cross-reference document fields |
| Results | View comparison results | Highlight matches and discrepancies |
| Investigation | Select an exception | Display conflicting values |
| Review | Record findings and corrective actions | Update exception status |
| Revalidation | Compare revised documents | Generate updated comparison results |
| Report | Preview and download report | Generate exception report |
| History | View previous comparisons | Display historical records |

## 15. Expected Benefits

- Reduced manual document comparison.
- Faster detection of purchasing discrepancies.
- Improved purchasing accuracy.
- Better visibility of unresolved exceptions.
- Easier investigation and correction of purchasing issues.
- Improved traceability of purchasing decisions.
