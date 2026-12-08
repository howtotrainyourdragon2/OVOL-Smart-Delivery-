# UC03 — Purchase Order Comparison & Discrepancy Management

## 1. Project Information

- Project Name: OVOL Smart Operations Management System
- Student Name: Wei Xiang
- Use Case ID: UC03
- Feature: Purchase Order Comparison & Discrepancy Management
- Problem Statement: PS 9C — PO vs Supplier Pricing Cross-Check

## 2. Problem Description

OVOL's purchasing staff manually compare re-order Excel spreadsheets, PDF purchase orders and supplier sales confirmations to identify differences in purchasing information.

Manually checking individual product entries is time-consuming and may result in discrepancies being overlooked, including incorrect unit prices, quantities, currencies, delivery dates and missing or additional products.

These discrepancies must be resolved before the purchase order is created in the ERP system.

## 3. Proposed Solution

Develop an automated purchase order comparison system that receives structured purchasing information from UC02 and compares the relevant details across the three documents.

The system uses the latest approved purchase order as the master record, identifies discrepancies and generates an exception report for purchasing staff to review.

## 4. Objectives

- Reduce manual purchasing document comparisons.
- Improve the accuracy of purchasing information.
- Automatically identify discrepancies between documents.
- Provide a clear overview of purchasing errors.
- Allow purchasing staff to investigate and resolve discrepancies.
- Prevent incorrect purchasing information from proceeding to ERP entry.

## 5. Actors

**Primary Actor:**
- Purchasing staff

**Supporting Actors:**
- Administrator
- Automated comparison system
- Purchasing Document Extraction & Management module
- Purchasing database

## 6. Preconditions

- The purchasing staff member is logged in.
- The staff member has the required access permissions.
- The purchasing documents have been uploaded through UC02.
- Relevant purchasing information has been extracted and reviewed.
- The latest approved purchase order has been identified.
- The purchasing record is marked Ready for Comparison.

## 7. Trigger

The purchasing staff member selects Start Comparison for a purchasing record that is ready for verification.

## 8. Main Flow

1. The purchasing staff member opens the PO Comparison page.
2. The system displays purchase orders that are ready for comparison.
3. The staff member selects a purchase order.
4. The system displays the associated re-order spreadsheet, approved purchase order and supplier sales confirmation.
5. The staff member selects Compare Documents.
6. The system retrieves the structured information from UC02.
7. The system identifies matching product line items across the documents.
8. The system uses the latest approved purchase order as the master record.
9. The system compares unit prices, quantities, currencies and delivery dates.
10. The system checks for missing and additional products.
11. The system displays the comparison results.
12. Matching information is clearly distinguished from discrepancies.
13. If discrepancies are found, the system creates discrepancy records and marks the purchase order as Requires Review.
14. The staff member reviews the discrepancies.
15. The staff member adds investigation notes and requests corrections where necessary.
16. Corrected purchasing documents are uploaded through UC02.
17. The staff member runs the comparison again.
18. Once every required check passes, the staff member confirms the verification.
19. The system marks the purchase order as Ready for ERP Entry.
20. The comparison results are saved for future reference.

## 9. Alternative Flows

### A1 — All Information Matches

1. The system completes the comparison.
2. No discrepancies are detected.
3. The staff member reviews the successful results.
4. The staff member confirms the verification.
5. The system marks the purchase order as Ready for ERP Entry.

### A2 — View Comparison History

1. The staff member opens Comparison History.
2. The system displays previous comparison records.
3. The staff member searches by PO number, supplier or status.
4. The staff member selects a comparison to view its results and associated documents.

### A3 — Review Discrepancy

1. The staff member selects a flagged discrepancy.
2. The system displays the expected value, actual value and source documents.
3. The staff member investigates the difference.
4. The staff member adds a review note.
5. The system saves the updated review information.
6. The discrepancy remains unresolved until the source information is corrected and successfully rechecked.

### A4 — Generate Exception Report

1. The staff member opens a comparison result containing discrepancies.
2. The staff member selects Generate Exception Report.
3. The system prepares a report containing the identified discrepancies.
4. The staff member previews the report.
5. The staff member downloads the report for further investigation.

### A5 — Delete Unfinished Comparison

1. The staff member selects an eligible unfinished comparison record.
2. The staff member selects Delete.
3. The system displays a confirmation message.
4. The staff member confirms deletion.
5. The original purchasing documents remain available.

## 10. Exception Flows

- Missing purchasing document: Prevent comparison and redirect the staff member to UC02.
- Missing master purchase order: Request confirmation of the latest approved PO.
- Unmatched product code: Flag the product for manual review.
- Ambiguous product match: Request staff confirmation instead of automatically matching uncertain products.
- Missing product: Flag the missing product as a discrepancy.
- Additional product: Flag the unexpected product as a discrepancy.
- Currency mismatch: Display both currency values without silently converting them.
- Invalid or missing comparison value: Flag the information for review.
- Comparison failure: Display an error and allow the staff member to retry.
- Outdated comparison: Require a new comparison when a source document changes.
- Unresolved discrepancies: Prevent the purchase order from being marked Ready for ERP Entry.
- Report generation failure: Preserve the comparison results and allow report generation to be retried.

## 11. Postconditions

- Purchasing information has been compared against the latest approved PO.
- Matching and mismatched information is clearly displayed.
- Detected discrepancies and review notes are stored.
- Exception reports are available for staff review.
- Only purchase orders that pass all required checks are marked Ready for ERP Entry.
- Previous comparison results remain available for reference.

## 12. CRUD Operations

| Operation | Function |
|---|---|
| Create | Create comparison records and discrepancy review records |
| Retrieve | View comparison results, discrepancies and exception reports |
| Update | Update discrepancy investigation notes and review information |
| Delete | Delete eligible unfinished comparison records |

## 13. Data Requirements

Comparison information:

- Comparison ID
- Purchase order record ID
- Master PO version
- Comparison date and time
- Total checks performed
- Number of matching fields
- Number of discrepancies
- Comparison status
- Reviewed by

Discrepancy information:

- Discrepancy ID
- Comparison ID
- Product code or description
- Discrepancy type
- Expected value
- Actual value
- Source document
- Investigation notes
- Resolution status

Exception report information:

- Report ID
- Comparison ID
- Report creation date
- Generated file
- Generated by

## 14. Business Rules and Validation

- The latest approved purchase order must be treated as the master record.
- Relevant information must be compared across all three purchasing documents.
- Product matching should use reliable product identifiers where available.
- Missing and additional products must be flagged.
- Unit price, quantity, currency and delivery date mismatches must be identified.
- The system must not automatically modify approved purchase order information to match a supplier document.
- Staff investigation notes must not automatically remove genuine discrepancies.
- Revised documents require a new comparison.
- All required checks must pass before ERP entry is permitted.
- Completed comparison results must be preserved for accountability.
- Staff remain responsible for entering verified purchasing information into OVOL's ERP system.

## 15. System Integration and Proposed Prototype Screens

UC01 provides authenticated access to the purchasing module.

UC03 receives extracted and reviewed purchasing information from UC02.

When document corrections are required, the purchasing staff member returns to UC02 to upload or review the revised information.

UC03 passes purchasing verification statuses and discrepancy counts to the shared operations dashboard.

Proposed screens:

1. PO Comparison Dashboard
2. Select Purchase Order
3. Document Comparison Preview
4. Comparison Processing
5. Comparison Results
6. Discrepancy List
7. Discrepancy Details
8. Discrepancy Review Form
9. Exception Report Preview
10. Comparison History
11. Verification Success
12. Comparison Error States
