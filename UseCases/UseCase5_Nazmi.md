# UC05 - Delivery Records & Export

## Project Information

- **Company:** OVOL Singapore
- **Project:** OVOL Smart Warehouse & Delivery Management System
- **Member:** Nazmi
- **Problem:** PS 9B – Delivery Note Photos to 3PL

## 1. Description

Warehouse personnel can access confirmed delivery details from the AI Picking Slip Extraction & Sorting System using this system.

They can then create, amend and remove delivery records (those deemed suitable for export). Multiple delivery records can also be chosen and viewed. An Excel file can then be produced for onward transmission to the 3PL partner business.

## 2. Business Problem

At present, OVOL warehouse personnel take pictures of picking slips and send them to the 3PL. The 3PL then manually enters delivery details onto Excel files.

This can be labour intensive and lead to mistakes being made – or details not being entered.

## 3. Objective

- To provide a centralised location for storing delivery details.
- Minimise manual input of delivery details.
- Enable easy management of delivery details.
- Produce Excel files for sending to the 3PL.
- Keep a record of exported files.

## 4. Actors

**Main:**
- Warehouse Staff

**Secondary:**
- Warehouse Supervisor

**External:**
- Third Party Logistics Provider (3PL)

**Supporting:**
- AI Picking Slip Extraction & Sorting System (Najib)

## 5. Trigger

Warehouse staff have received confirmed details relating to picking slips and require to set up delivery details for transmission to the 3PL.

## 6. Pre-conditions

- User is logged in.
- User has access to Delivery Records.
- Confirmed details relating to picking slips are available (from Najib’s system).

## 7. Post-conditions

- Delivery records stored.
- Selected delivery records exported to Excel.
- Excel file downloaded.
- Exported file added to Export History.

## 8. Main Flow – Successfully Managing and Exporting Delivery Details

1. Opens Delivery Records.
2. Displays list of delivery records.
3. Clicks on ‘Import Verified Information’.
4. System shows confirmed details for picking slips (received from Najib’s system).
5. User clicks on confirmed picking slip.
6. System automatically populates delivery details.
7. User checks details and stores delivery details.
8. System checks details and sets up delivery record.
9. User looks up delivery records.
10. User amends (where necessary) delivery details and stores them.
11. User removes (after confirming) unsuitable draft delivery records.
12. User selects finished delivery records.
13. User clicks on ‘Export to Excel’.
14. System shows Excel file for checking.
15. User checks Excel file and confirms that it should be exported.
16. System checks selected delivery records.
17. System produces Excel file.
18. User downloads Excel file (for sending to 3PL).
19. System adds newly produced Excel file to Export History.
20. User can then look-up and download previously produced Excel files (from Export History).

## 9. Alternative and Exception Scenarios

### Alternative Scenario 1 – No/Incorrect Details

1. User sets up (or amends) delivery details.
2. Details are either not entered, or are incorrectly entered.
3. System identifies these areas.
4. System does not allow user to label an incomplete delivery record as ready for exporting.
5. User amends details.
6. System checks details and stores amended delivery details.
7. Continue with main flow.

### Alternative Scenario 2 – Existing Delivery Record

1. User clicks on confirmed picking slip(s) – some of which have already been imported.
2. System recognises that delivery records already exist.
3. System alerts user that duplicate delivery records exist.
4. System does not allow user to create duplicate delivery records.
5. Instead user looks up existing delivery records.
6. Continue with main flow.

### Alternative Scenario 3 – No Delivery Records Selected

1. User clicks on ‘Export to Excel’ without first selecting any delivery records.
2. System alerts user and asks them to select one or more delivery records.
3. User selects appropriate delivery records.
4. System shows Excel file for checking.
5. Continue with main flow.

## 10. CRUD Operations

| Operation | Functionality |
|---|---|
| Create | Set up delivery records using confirmed details from picking slips. |
| Retrieve | Look up (search and filter where required) delivery records and exported files. |
| Update | Amend delivery details (before exporting). |
| Delete | Remove unsuitable draft delivery records. |

## 11. Business Rules

- Only confirmed details from picking slips can be imported.
- Duplicate delivery records cannot be created.
- Before exporting delivery details must be fully completed.
- Total order weight must be a positive number.
- If given, pallet count must be a whole number.
- Zero cannot be used to represent unavailable pallets.
- Original delivery notes must be maintained.
- Special items and delivery constraints must be exported.
- At least one delivery record must be selected for exporting.
- Only fully completed delivery records can be exported.
- Only suitable draft delivery records can be removed.
- Past exported delivery records and Excel files should be kept (for reference).

## 12. Delivery Details

Delivery records (and Excel files) will include:

- Delivery Order (DO)
- Customer
- Address
- Total order weight (and type)
- Pallet count (where applicable)
- Delivery notes
- Special items/S&D

**Note:** Special items are foam board, PVC and rolls.

Any additional delivery instructions will also be stored within delivery notes.

## 13. User Workflow

| Stage | User Action | System Response |
|---|---|---|
| Import | Select confirmed picking slip(s) | System retrieves delivery details |
| Create | Check and store details | System creates delivery record |
| Retrieve | Look up delivery records | System shows delivery details |
| Update | Amend delivery details | System checks and stores amended details |
| Delete | Remove unsuitable draft records | System prompts for confirmation then deletes draft records |
| Select | Choose delivery records | System prepares selected delivery records for export |
| Preview | Check Excel file | System presents organised details in Excel format |
| Export | Confirm and download Excel file | System creates Excel file |
| History | Look up past exported files | System shows list of previously exported files |
