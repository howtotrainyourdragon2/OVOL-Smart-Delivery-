# UC01 - Picking Slip Management

## Student Information

- Name: [Tanay Bidkar]
- Company: OVOL
- Problem Statement: PS 9B
- Feature: Picking Slip Management

## 1. Description

The Picking Slip Management feature allows OVOL warehouse staff to upload, view, replace and delete picking slip files in one system.

The uploaded files will be prepared for automatic data extraction so that delivery information does not have to be manually entered from photographs.

This feature focuses on ad hoc deliveries to printing companies and does not cover batch deliveries.

## 2. Business Problem

Currently, warehouse staff take pictures of printed picking slips and send them to the 3PL provider. The 3PL then has to manually enter the information into a spreadsheet.

Since picking slips are originally generated in TXT format, uploading the original files directly can reduce unnecessary steps and manual work.

## 3. Objective

- Allow staff to upload and manage picking slips digitally.
- Reduce the need to take photographs of picking slips.
- Make uploaded documents easier to find and manage.
- Prepare picking slips for automatic data extraction.
- Prevent incorrect or duplicate file uploads.

## 4. Actors

Primary Actor:

- OVOL warehouse staff

Supporting System Features:

- AI Extraction and Verification
- Delivery Record Management

## 5. Trigger

Warehouse staff opens the Picking Slips page when they need to upload a new picking slip or manage an existing file.

## 6. Preconditions

- Warehouse staff must have access to the system.
- Staff must have the original picking slip file.
- Existing files must be available before they can be viewed, replaced or deleted.

## 7. Postconditions

- Valid picking slip files are successfully uploaded and stored.
- Uploaded files are available for automatic data extraction.
- Incorrect files can be replaced.
- Deleted files are removed from the active file list.
- Invalid files are prevented from being processed.

## 8. Main Flow

1. Staff opens the Picking Slips page.
2. The system displays previously uploaded files.
3. Staff clicks Upload Picking Slip.
4. Staff selects a TXT file from their device.
5. The system checks whether the file is valid.
6. The system displays a preview of the file.
7. Staff checks the preview and confirms the upload.
8. The system saves the picking slip.
9. The system displays a successful upload message.
10. The uploaded file is marked as Ready for Extraction.
11. Staff clicks Extract Information to proceed to AI Extraction and Verification.

## 9. Alternative Flows

### A1 - View Picking Slip

1. Staff opens the Picking Slips page.
2. Staff searches for an uploaded file.
3. Staff selects the file.
4. The system displays the original picking slip and its processing status.

### A2 - Replace Picking Slip

1. Staff selects an existing eligible picking slip.
2. Staff clicks Replace.
3. Staff selects the correct file.
4. The system validates and previews the replacement file.
5. Staff confirms the replacement.
6. The system updates the file and requires extraction again if necessary.

### A3 - Delete Picking Slip

1. Staff selects an eligible picking slip.
2. Staff clicks Delete.
3. The system displays a confirmation message.
4. Staff confirms the deletion.
5. The file is removed from the active file list.

### A4 - Cancel Upload

1. Staff clicks Cancel before confirming the upload.
2. The system discards the selected file.
3. Staff returns to the Picking Slips page.

## 10. Exception Flows

### E1 - Invalid File Format

If staff uploads an unsupported file format, the system displays an error message and requests a valid TXT file.

### E2 - Empty or Unreadable File

If the uploaded file is empty or cannot be read, the system prevents the upload and asks staff to select another file.

### E3 - Duplicate File

If the same file has already been uploaded, the system displays a warning and allows staff to view the existing file.

### E4 - Upload Failure

If the upload fails, the system displays an error message and allows staff to try again.

### E5 - Restricted Deletion

If a picking slip is linked to an exported delivery record, the system prevents permanent deletion to preserve the original delivery information.

## 11. CRUD Operations

- *Create:* Upload a new picking slip.
- *Retrieve:* View, search and preview uploaded picking slips.
- *Update:* Replace an incorrect picking slip.
- *Delete:* Remove eligible picking slip files.

## 12. Picking Slip Information

Each uploaded picking slip contains the following information:

- File ID
- File name
- File format
- Original file contents
- Upload date and time
- Processing status
- Linked extraction or delivery record, if available

## 13. Business Rules

- Original TXT picking slips are the preferred input for the proposed system.
- Uploaded files must be validated before processing.
- The original picking slip must be available for staff verification.
- Duplicate uploads should be prevented where possible.
- Replaced files must be processed again if previous extraction results are no longer accurate.
- Files linked to exported delivery records cannot be permanently deleted.
- Valid uploaded files are made available to the AI Extraction and Verification feature.

## 14. User Journey

1. Staff opens the Picking Slips page.
2. Staff selects and uploads a picking slip.
3. The system validates the file.
4. Staff previews and confirms the upload.
5. The system saves the picking slip.
6. Staff can view, replace or delete eligible files.
7. The uploaded file is ready for automatic data extraction.

## 15. Expected Benefits

- Less reliance on taking photographs of picking slips.
- Faster preparation of delivery information.
- Easier management of uploaded documents.
- Fewer incorrect or duplicate files.
- Reduced manual work for warehouse staff and the 3PL.
