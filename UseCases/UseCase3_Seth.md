# UC03 - Special Handling Management

## Student Information

- Name: [Your Name]
- Company: OVOL
- Problem Statement: PS 9B
- Feature: Special Handling Management

## 1. Description

The Special Handling Management feature allows OVOL warehouse staff to identify and manage delivery orders that contain special items or important delivery restrictions.

The system checks stock descriptions and delivery remarks to suggest special-handling flags. Staff can review, correct and confirm these flags before the delivery records are exported.

This feature focuses on ad hoc deliveries to printing companies and does not cover batch deliveries.

## 2. Business Problem

OVOL supplies special items such as foam boards, PVC and rolls that may require different vehicle or loading arrangements.

Some delivery orders also contain important instructions such as urgent delivery timings, vehicle-size restrictions and difficult delivery access.

These details may be overlooked when delivery information is manually entered into a spreadsheet.

## 3. Objective

- Automatically identify special items from stock descriptions.
- Highlight important delivery remarks and restrictions.
- Allow staff to review and correct special-handling information.
- Ensure important delivery instructions are communicated to the 3PL.
- Support better vehicle and loading decisions.

## 4. Actors

Primary Actor:

- OVOL warehouse staff

Supporting Actor:

- 3PL coordinator

Supporting System Features:

- AI Extraction and Verification
- Delivery Record Management
- 3PL Export Management

## 5. Trigger

Warehouse staff opens the Special Handling page to review an extracted delivery order or manage special-handling rules.

## 6. Preconditions

- Warehouse staff must have access to the system.
- Extracted stock descriptions or delivery remarks must be available for reviewing an order.
- Staff must have permission to manage special-handling rules.

## 7. Postconditions

- Special items and delivery restrictions are identified.
- Staff can review and correct suggested flags.
- Confirmed special-handling information is saved.
- New or updated handling rules are available for future orders.
- Confirmed information is passed back to AI Extraction and Verification.

## 8. Main Flow

1. Staff opens the Special Handling page.
2. The system displays the extracted stock descriptions and delivery remarks.
3. The system checks the information against existing handling rules.
4. The system identifies special items such as foam boards, PVC and rolls.
5. The system highlights important delivery instructions and restrictions.
6. Staff reviews the suggested flags.
7. Staff adds, edits or removes flags if necessary.
8. Staff checks whether the delivery is an S&D order using the available source information.
9. Staff clicks Confirm Handling Information.
10. The system saves the confirmed information.
11. Staff returns to AI Extraction and Verification to complete final verification.

## 9. Alternative Flows

### A1 - Create Special Handling Rule

1. Staff opens the Handling Rules page.
2. Staff clicks Add Rule.
3. Staff enters the rule name, keyword, category and description.
4. Staff clicks Save Rule.
5. The system validates and saves the new rule.

### A2 - Edit Special Handling Rule

1. Staff selects an existing handling rule.
2. Staff clicks Edit.
3. Staff updates the required information.
4. Staff clicks Save Changes.
5. The system validates and updates the rule.

### A3 - Delete Special Handling Rule

1. Staff selects an eligible handling rule.
2. Staff clicks Delete.
3. The system asks staff to confirm the deletion.
4. Staff confirms the deletion.
5. The rule is removed from active use without removing previously confirmed order information.

### A4 - Manually Add Special Handling Flag

1. Staff identifies a special item or delivery restriction that was not detected.
2. Staff clicks Add Flag.
3. Staff enters the required handling information.
4. Staff saves the flag.
5. The system includes the flag in the current delivery order.

### A5 - No Special Handling Required

1. Staff reviews the stock descriptions and delivery remarks.
2. Staff confirms that no special handling is required.
3. The system records the review result.
4. Staff returns to the verification page.

## 10. Exception Flows

### E1 - Unrecognised Stock Description

If the system cannot identify a stock description confidently, it highlights the information for staff review instead of assigning an incorrect handling requirement.

### E2 - Unclear Delivery Instructions

If a delivery instruction is unclear, staff must review the original remarks and clarify the information before confirming it.

### E3 - Invalid Handling Rule

If staff leaves required rule information blank, the system displays an error message and prevents the rule from being saved.

### E4 - Duplicate Handling Rule

If the same handling rule already exists, the system displays a warning to prevent duplicate rules.

### E5 - Missing Source Information

If stock descriptions or important delivery remarks are missing and the review cannot be completed, the order remains Pending Review until the information is checked.

## 11. CRUD Operations

- **Create:** Add new special-handling rules or order flags.
- **Retrieve:** View and search existing handling rules and flagged orders.
- **Update:** Edit handling rules or correct special-handling information.
- **Delete:** Remove eligible handling rules or incorrect unconfirmed flags.

## 12. Special Handling Information

Each special-handling rule contains the following information:

- Rule ID
- Rule name
- Matching keyword or phrase
- Handling category
- Flag description
- Active status

Each special-handling flag contains:

- Linked delivery order or extraction draft
- Special item or restriction
- Original stock description
- Item dimensions (if available)
- Delivery instructions
- Review status

## 13. Business Rules

- Special items such as foam boards, PVC and rolls must be clearly indicated.
- Special items should be identified using stock descriptions.
- Important delivery instructions must be preserved.
- Staff must be able to correct suggested handling flags.
- Original stock descriptions and delivery remarks must remain available.
- The system must not automatically decide vehicle requirements without sufficient information.
- Special-handling information must be reviewed before final verification.
- Confirmed special-handling information must be included in the delivery record and 3PL export.
- Changes to handling rules must not silently change previously verified or exported delivery records.

## 14. User Journey

1. Staff opens the Special Handling page.
2. The system displays suggested special-item flags and delivery restrictions.
3. Staff checks the information against the original picking slip.
4. Staff adds or corrects handling information when necessary.
5. Staff confirms the reviewed information.
6. The system saves the confirmed flags.
7. The handling information is returned to AI Extraction and Verification.
8. The confirmed information becomes available for delivery coordination and export.

## 15. Expected Benefits

- Reduced risk of overlooking special items.
- Better communication of important delivery instructions.
- Improved support for vehicle and loading decisions.
- Easier identification of urgent or restricted deliveries.
- Better coordination between OVOL and the 3PL.
