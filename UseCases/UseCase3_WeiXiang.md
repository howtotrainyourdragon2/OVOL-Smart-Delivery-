# UC03 - Automated Purchasing Comparison & Exception Management

## Project Information

- Company: OVOL Singapore
- Project: OVOL Smart Warehouse & Delivery Management System
- Member: Wei Xiang
- Problem Statement: PS 9C - PO vs Supplier Pricing Cross-Check

## 1. Description

The Automated Purchasing Comparison & Exception Management
System receives verified purchasing information from the
Purchasing Document Extraction & Management System.

The system automatically compares information from the
Re-order Excel file, Purchase Order and Supplier Sales
Confirmation.

Purchasing staff can identify discrepancies, review
exceptions and generate reports containing the
comparison results.

## 2. Business Problem

OVOL purchasing staff currently compare purchasing
documents manually to identify differences in
prices, quantities and delivery information.

This process is time-consuming and may result in
important discrepancies being overlooked.

## 3. Objective

- Automate purchasing document comparisons.
- Identify mismatching purchasing information.
- Use the latest approved PO as the master document.
- Allow staff to review identified discrepancies.
- Generate exception reports.
- Maintain purchasing comparison history.

## 4. Actors

Primary Actor:
- Purchasing Staff

Secondary Actor:
- Authorised Purchasing Approver

External Actor:
- Supplier

Supporting System:
- Purchasing Document Extraction & Management System

## 5. Trigger

Purchasing staff receive verified purchasing information
and need to check whether the documents agree.

## 6. Preconditions

- The staff member is logged in.
- The staff member has access to Document Comparison.
- The purchasing documents have been uploaded and processed.
- Verified purchasing information is available.
- The latest approved PO revision has been identified.

## 7. Postconditions

- A purchasing comparison record is created.
- Matching and mismatching information is identified.
- Detected discrepancies are recorded.
- Purchasing review notes are saved.
- An exception report is generated and available for download.
- Comparison results are retained in the comparison history.
- Purchasing information with unresolved discrepancies
  remains pending review.

## 8. Main Flow - Successful Comparison and Exception Reporting

1. The staff member opens Document Comparison.

2. The system displays existing comparison records.

3. The staff member selects New Comparison.

4. The system displays verified purchasing records
   received from the document extraction module.

5. The staff member selects a verified purchasing record.

6. The system creates a comparison record.

7. The staff member selects Run Comparison.

8. The system retrieves the structured purchasing information
   from the three documents.

9. The system compares relevant purchasing fields using
   the latest approved PO as the master document.

10. The system displays matching and mismatching information.

11. The staff member selects an identified discrepancy.

12. The system displays the expected and conflicting values.

13. The staff member enters review notes and a
    proposed corrective action.

14. The system saves the updated exception information.

15. The staff member selects Generate Report.

16. The system displays the exception report preview.

17. The staff member downloads the generated report.

18. The staff member opens Comparison History and
    views the completed comparison.

19. The staff member deletes a separate unused draft
    comparison after confirming the deletion.

20. The system updates the comparison records list.

## 9. Alternative and Exception Flows

### Alternative Flow 1 - Unverified Purchasing Information

1. The staff member selects a purchasing record
   that has not been verified.
2. The system displays a verification warning.
3. The system prevents the comparison from starting.
4. The staff member selects a verified purchasing record.
5. The system allows the comparison to proceed.
6. The main flow continues.

### Alternative Flow 2 - Missing Comparison Information

1. The system detects missing information required
   for a valid comparison.
2. The system highlights the affected purchasing field.
3. The system marks the information as requiring review.
4. The staff member returns the record for correction
   through the document extraction module.
5. The corrected information is verified.
6. The staff member runs the comparison again.
7. The main flow continues.

### Alternative Flow 3 - Attempt to Approve Unresolved Exceptions

1. The staff member attempts to confirm validation
   while discrepancies remain unresolved.
2. The system displays an unresolved exceptions warning.
3. The system prevents final validation.
4. The staff member returns to the exception details.
5. The staff member records the required corrective action.
6. The record remains pending review until corrected
   documents are received and successfully compared.
7. The staff member can continue generating the
   exception report.

## 10. CRUD Operations

| Operation | Functionality |
|-----------|---------------|
| Create | Create comparison records and detected exception records |
| Retrieve | View comparison results, exceptions and report history |
| Update | Update exception review notes and corrective actions |
| Delete | Delete unused draft comparison records |

Completed comparisons and detected discrepancies
must be retained for reference.

## 11. Business Rules and Validation

- Only verified purchasing information can be compared.
- The Re-order Excel file is the purchasing demand source.
- The latest approved PO is the master purchasing document.
- Related products must be matched before comparison.
- Relevant fields must be compared where available.
- Price, quantity, currency and delivery date
  discrepancies must be flagged.
- Missing or additional products must be flagged.
- Missing required information must not be treated
  as a matching value.
- Non-applicable fields must be clearly identified.
- Unresolved discrepancies must prevent final validation.
- Revised documents must be compared again before approval.
- Only authorised purchasing staff can confirm validation.
- Detected discrepancies cannot be deleted to make
  a comparison pass.
- The system does not automatically create Purchase Orders
  in OVOL's existing ERP.

## 12. Comparison Information

The system compares relevant information including:

- Product code and description
- Product specifications
- Quantity
- Unit price
- Currency
- Delivery date
- Missing products
- Additional products

Exception reports contain:

- Purchasing reference
- PO number
- Affected product
- Expected value
- Conflicting value
- Discrepancy type
- Review notes
- Corrective action
- Validation status

## 13. User Journey

| Stage | User Action | System Response |
|-------|-------------|-----------------|
| Create | Select verified purchasing record | Create comparison record |
| Compare | Run comparison | Check purchasing information |
| Retrieve | View comparison results | Display matches and discrepancies |
| Review | Select an exception | Display conflicting values |
| Update | Enter review notes | Save corrective action |
| Report | Generate exception report | Display report preview |
| Download | Download report | Provide generated report |
| History | View previous comparison | Display saved results |
| Delete | Remove unused draft | Confirm and delete draft |

## 14. Expected Benefits

- Reduced manual purchasing document comparison.
- Faster identification of purchasing discrepancies.
- Improved purchasing accuracy.
- Easier review of purchasing exceptions.
- Better traceability of purchasing information.
