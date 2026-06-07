# Agentic Data Onboarding Platform: User Interaction Design Through Use Cases

## 1. Document Purpose

This document defines the user interaction design for the Agentic Data Onboarding Platform MVP.

The purpose of this document is to describe how stakeholders, admins, and the system interact with the platform across major onboarding scenarios.

This document is intended to support later design of:

- UI screens
- API contracts
- Backend workflows
- Processing journal events
- Notification flows
- Status models
- Storage interactions

This document does not define detailed UI wireframes or API specifications. It defines interaction-level use cases that can be converted into screen flows and API designs later.

---

## 2. MVP Interaction Scope

The MVP interaction design covers the following user journeys:

- Stakeholder logs in and accesses tenant workspace
- Stakeholder uploads a CSV file
- System creates a batch
- System stores the raw file
- System performs basic validation
- System checks schema drift against previous successful load
- System performs simple validation
- System stores processed file or bad records
- System sends notification
- Stakeholder views processing status
- Stakeholder views failure reason and bad-records reference
- Admin views upload history
- Admin searches processing journal
- Admin reviews schema drift and processing failures

---

## 3. Out of Scope for MVP Interaction Design

The following interactions are excluded from MVP:

- Rule lifecycle management
- Rule approval workflow
- Rule versioning
- Schema registry management
- Formal schema baseline management
- Schema version approval
- Data classification workflow
- PII detection or masking workflow
- Prompt-injection review workflow
- Advanced security administration
- Tenant quota administration
- Cost dashboard
- Advanced observability dashboard
- Auto-remediation workflow
- Row-level correction UI
- Manual reprocessing workflow unless added in a later release

---

## 4. Primary Actors

| Actor | Description |
|---|---|
| Stakeholder | User who uploads CSV files and monitors their processing status. |
| Admin | Platform operator who views upload history, failures, schema drift events, bad-records references, and journal entries. |
| System | Backend platform components responsible for file storage, validation, schema drift detection, bad-records handling, notification, and journal creation. |
| Notification Service | Service responsible for sending success, failure, and drift notifications. |
| Storage Service | Service responsible for storing raw files, processed files, bad records, and journal artifacts. |
| Validation Service | Service responsible for basic validation and simple file validation. |
| Schema Check Service | Service responsible for comparing current uploaded schema with previous successful load schema. |
| Journal Service | Service responsible for writing and retrieving processing journal events. |

---

## 5. Key UI Modules Needed Later

| UI Module | Purpose |
|---|---|
| Login / Access Entry | Allows user to enter the platform. |
| Tenant Workspace | Shows tenant-specific onboarding area. |
| Dataset Selection | Allows user to select the dataset for upload. |
| File Upload Page | Allows stakeholder to upload CSV file. |
| Upload Confirmation Page | Shows batch ID and initial upload status. |
| Processing Status Page | Shows lifecycle status of uploaded file. |
| Upload History Page | Shows past uploads for tenant or user. |
| Failure Details Page | Shows failure reason and bad-records reference. |
| Schema Drift Details Page | Shows detected schema differences. |
| Processing Journal View | Shows lifecycle events for a batch. |
| Admin Dashboard | Allows admin to search and review uploads across tenants. |
| Notification Center | Shows notification history, if required in MVP. |

---

## 6. Key API Capability Areas Needed Later

| API Area | Purpose |
|---|---|
| Tenant API | Fetch tenant context and available datasets. |
| Dataset API | Fetch datasets available for upload. |
| Upload API | Create upload request and batch ID. |
| File Storage API | Store raw files, processed files, and bad records. |
| Validation API | Trigger and retrieve validation results. |
| Schema Check API | Compare current schema with previous successful load schema. |
| Status API | Retrieve current processing status by batch ID. |
| Journal API | Retrieve processing journal events. |
| Notification API | Send and track notifications. |
| Admin Search API | Search uploads and journal events across tenants. |

---

# 7. End-to-End User Journey

## 7.1 Happy Path Journey

```text
Stakeholder opens platform
        ↓
Stakeholder selects tenant workspace
        ↓
Stakeholder selects dataset
        ↓
Stakeholder uploads CSV file
        ↓
System creates batch ID
        ↓
System stores raw file
        ↓
System performs basic validation
        ↓
System compares schema with previous successful load
        ↓
No schema drift detected
        ↓
System performs simple validation
        ↓
Validation passes
        ↓
System stores processed file
        ↓
System updates journal
        ↓
System sends success notification
        ↓
Stakeholder views processed status
```

---

## 7.2 Failure Path Journey

```text
Stakeholder uploads CSV file
        ↓
System creates batch ID
        ↓
System stores raw file
        ↓
System performs validation
        ↓
Validation fails
        ↓
System stores failed file or bad records in tenant-specific bad-records storage
        ↓
System updates journal
        ↓
System sends failure notification
        ↓
Stakeholder opens status page
        ↓
Stakeholder views failure reason and bad-records reference
```

---

## 7.3 Schema Drift Journey

```text
Stakeholder uploads CSV file
        ↓
System creates batch ID
        ↓
System stores raw file
        ↓
System extracts current schema
        ↓
System retrieves schema from previous successful load
        ↓
System compares schemas
        ↓
Schema drift detected
        ↓
System stops or pauses processing
        ↓
System records schema drift details in journal
        ↓
System sends schema drift notification
        ↓
Stakeholder or admin views schema drift details
```

---

# 8. Use Case Inventory

| Use Case ID | Use Case Name | Primary Actor |
|---|---|---|
| UC-001 | Access Tenant Workspace | Stakeholder |
| UC-002 | View Dataset Upload Page | Stakeholder |
| UC-003 | Upload CSV File | Stakeholder |
| UC-004 | Create Upload Batch | System |
| UC-005 | Store Raw File | System |
| UC-006 | Perform Basic File Validation | System |
| UC-007 | Handle Basic Validation Failure | System |
| UC-008 | Detect First Load | System |
| UC-009 | Perform Previous-Load Schema Drift Check | System |
| UC-010 | Handle Schema Drift | System |
| UC-011 | Perform Simple Validation | System |
| UC-012 | Handle Validation Success | System |
| UC-013 | Handle Validation Failure and Store Bad Records | System |
| UC-014 | Send Notification | Notification Service |
| UC-015 | View Upload Processing Status | Stakeholder |
| UC-016 | View Failure and Bad-Records Details | Stakeholder |
| UC-017 | View Processing Journal for Batch | Stakeholder / Admin |
| UC-018 | Search Upload History | Admin |
| UC-019 | Review Schema Drift Events | Admin |
| UC-020 | Review Failed Uploads | Admin |
| UC-021 | Handle Duplicate Upload | System |
| UC-022 | Handle Technical Processing Failure | System |

---

# 9. Detailed Use Cases

---

## UC-001: Access Tenant Workspace

### Description

The stakeholder accesses the platform and enters their tenant-specific workspace.

### Primary Actor

Stakeholder

### Goal

Allow stakeholder to access the correct tenant context before uploading files.

### Trigger

Stakeholder opens the platform.

### Preconditions

- Stakeholder has access to the platform.
- Stakeholder is associated with one or more tenants.
- Tenant workspace exists.

### Main User Interaction Flow

| Step | Actor | Interaction |
|---|---|---|
| 1 | Stakeholder | Opens the platform. |
| 2 | System | Authenticates or identifies the stakeholder. |
| 3 | System | Retrieves tenant or stakeholder context. |
| 4 | System | Displays available tenant workspace. |
| 5 | Stakeholder | Selects tenant workspace if multiple tenants are available. |
| 6 | System | Loads tenant-specific upload dashboard. |

### Alternate Flows

| Alternate Flow | Description |
|---|---|
| No tenant assigned | System displays access error or asks user to contact admin. |
| Multiple tenants assigned | User selects the tenant before proceeding. |
| Tenant inactive | System prevents upload and shows tenant inactive message. |

### UI Data Needed

| Field | Description |
|---|---|
| tenant_id | Tenant identifier. |
| tenant_name | Tenant display name. |
| user_name | Logged-in user name. |
| user_role | Stakeholder or admin role. |
| available_datasets | Datasets available for the selected tenant. |

### API Capability Needed Later

| API | Purpose |
|---|---|
| Get User Context | Fetch user identity, role, and tenant mapping. |
| Get Tenant Workspace | Fetch tenant details and available datasets. |

### Journal Events

No file-processing journal event is required for simple workspace access.

---

## UC-002: View Dataset Upload Page

### Description

The stakeholder selects a dataset and opens the upload page for that dataset.

### Primary Actor

Stakeholder

### Goal

Allow stakeholder to upload a CSV file against a specific dataset.

### Trigger

Stakeholder selects a dataset from tenant workspace.

### Preconditions

- Stakeholder has selected a tenant.
- At least one dataset is available.
- Stakeholder has permission to upload for the dataset.

### Main User Interaction Flow

| Step | Actor | Interaction |
|---|---|---|
| 1 | Stakeholder | Opens tenant workspace. |
| 2 | System | Displays list of datasets. |
| 3 | Stakeholder | Selects dataset. |
| 4 | System | Opens upload page for selected dataset. |
| 5 | System | Displays upload instructions and accepted file type. |

### UI Data Needed

| Field | Description |
|---|---|
| dataset_id | Dataset identifier. |
| dataset_name | Dataset name. |
| accepted_file_type | CSV. |
| max_file_size | MVP-supported file-size limit. |
| last_successful_load_timestamp | Timestamp of last successful load, if available. |
| last_successful_schema_summary | Optional schema summary from previous successful load. |

### API Capability Needed Later

| API | Purpose |
|---|---|
| Get Dataset Details | Fetch dataset metadata and upload eligibility. |
| Get Last Successful Load Summary | Fetch previous successful load summary for display. |

### Journal Events

No journal event is required until file upload starts.

---

## UC-003: Upload CSV File

### Description

The stakeholder uploads a CSV file for a selected tenant and dataset.

### Primary Actor

Stakeholder

### Goal

Submit a CSV file for onboarding.

### Trigger

Stakeholder selects a CSV file and clicks upload.

### Preconditions

- Stakeholder has selected tenant and dataset.
- File is available on stakeholder machine.
- File is expected to be CSV.
- File size is within the agreed MVP limit.

### Main User Interaction Flow

| Step | Actor | Interaction |
|---|---|---|
| 1 | Stakeholder | Clicks Upload File. |
| 2 | UI | Opens file picker. |
| 3 | Stakeholder | Selects CSV file. |
| 4 | UI | Displays selected file name and size. |
| 5 | Stakeholder | Confirms upload. |
| 6 | System | Creates upload request. |
| 7 | System | Generates batch ID. |
| 8 | System | Accepts file for storage. |
| 9 | UI | Displays upload accepted message with batch ID. |
| 10 | UI | Redirects stakeholder to processing status page. |

### Alternate Flows

| Alternate Flow | Description |
|---|---|
| Unsupported file type | UI or system rejects file and shows message. |
| File too large | UI or system rejects file and shows file-size message. |
| Upload interrupted | UI shows upload failed and allows user to retry upload. |
| Dataset not selected | UI asks stakeholder to select dataset before upload. |

### UI Data Needed

| Field | Description |
|---|---|
| tenant_id | Selected tenant. |
| dataset_id | Selected dataset. |
| file_name | Selected file name. |
| file_size | Selected file size. |
| uploaded_by | User uploading the file. |

### API Capability Needed Later

| API | Purpose |
|---|---|
| Create Upload Batch | Create batch ID and upload metadata record. |
| Upload File | Upload file to tenant-specific raw storage. |
| Get Upload Status | Retrieve status after upload. |

### Journal Events

| Event Type | Status |
|---|---|
| Upload Requested | Uploaded |
| Batch Created | Uploaded |
| File Upload Accepted | Uploaded |

---

## UC-004: Create Upload Batch

### Description

The system creates a unique batch for each uploaded file.

### Primary Actor

System

### Goal

Create traceable processing identity for the uploaded file.

### Trigger

Stakeholder submits file upload.

### Preconditions

- Tenant ID is known.
- Dataset ID is known.
- File metadata is available.

### Main System Flow

| Step | Actor | Interaction |
|---|---|---|
| 1 | System | Receives upload request. |
| 2 | System | Validates tenant and dataset context. |
| 3 | System | Generates unique batch ID. |
| 4 | System | Captures file metadata. |
| 5 | System | Creates initial batch record. |
| 6 | System | Writes journal entry. |
| 7 | System | Returns batch ID to UI. |

### System Data Created

| Field | Description |
|---|---|
| batch_id | Unique processing batch identifier. |
| tenant_id | Tenant identifier. |
| dataset_id | Dataset identifier. |
| file_name | Uploaded file name. |
| file_size | Uploaded file size. |
| upload_timestamp | Upload timestamp. |
| uploaded_by | User who uploaded file. |
| status | Initial batch status. |

### API Capability Needed Later

| API | Purpose |
|---|---|
| POST /upload-batches | Create a batch for file upload. |

### Journal Events

| Event Type | Status |
|---|---|
| Batch Created | Uploaded |

---

## UC-005: Store Raw File

### Description

The system stores the uploaded CSV file in tenant-specific raw storage.

### Primary Actor

System

### Goal

Persist the uploaded file before validation begins.

### Trigger

Upload batch is created and file upload begins.

### Preconditions

- Batch ID exists.
- Tenant-specific raw storage path exists.
- File is available for storage.

### Main System Flow

| Step | Actor | Interaction |
|---|---|---|
| 1 | System | Receives uploaded file stream or file object. |
| 2 | System | Determines tenant-specific raw storage path. |
| 3 | System | Stores raw file. |
| 4 | System | Generates raw file storage reference. |
| 5 | System | Updates batch status to Raw File Stored. |
| 6 | System | Writes journal entry. |

### Storage Path Example

```text
/storage/{tenant_id}/raw/{dataset_name}/{batch_id}/{file_name}
```

### API Capability Needed Later

| API | Purpose |
|---|---|
| Store Raw File | Store uploaded file in raw storage. |
| Update Batch Status | Update status to Raw File Stored. |
| Write Journal Event | Record raw file storage event. |

### Journal Events

| Event Type | Status |
|---|---|
| Raw File Stored | Raw File Stored |

---

## UC-006: Perform Basic File Validation

### Description

The system performs basic validation on the uploaded file before schema drift detection.

### Primary Actor

System

### Goal

Ensure the file is suitable for further processing.

### Trigger

Raw file has been stored successfully.

### Preconditions

- Raw file exists.
- Batch ID exists.
- Tenant and dataset are known.

### Main System Flow

| Step | Actor | Interaction |
|---|---|---|
| 1 | System | Opens the raw file. |
| 2 | System | Checks file extension or format. |
| 3 | System | Checks file readability. |
| 4 | System | Checks file is not empty. |
| 5 | System | Checks header row exists. |
| 6 | System | Checks file size is within MVP limit. |
| 7 | System | Updates status based on result. |
| 8 | System | Writes journal entry. |

### Basic Validation Checks

| Check | Expected Result |
|---|---|
| File type | CSV |
| File readability | File can be opened and parsed. |
| File empty check | File has content. |
| Header check | File has header row. |
| Size check | File size is within MVP-supported limit. |

### Success Outcome

File proceeds to schema drift detection.

### Failure Outcome

File is marked as Basic Validation Failed.

### API Capability Needed Later

| API | Purpose |
|---|---|
| Trigger Basic Validation | Start basic validation for a batch. |
| Get Basic Validation Result | Retrieve basic validation result. |
| Update Batch Status | Update status based on validation outcome. |

### Journal Events

| Event Type | Status |
|---|---|
| Basic Validation Started | Basic Validation In Progress |
| Basic Validation Passed | Basic Validation In Progress |
| Basic Validation Failed | Basic Validation Failed |

---

## UC-007: Handle Basic Validation Failure

### Description

The system handles files that fail basic validation.

### Primary Actor

System

### Goal

Stop processing, preserve failed file, notify stakeholder, and update journal.

### Trigger

Basic file validation fails.

### Preconditions

- Batch ID exists.
- Raw file exists.
- Failure reason is known.

### Main System Flow

| Step | Actor | Interaction |
|---|---|---|
| 1 | System | Marks batch as Basic Validation Failed. |
| 2 | System | Moves or copies file to bad-records storage if required. |
| 3 | System | Records bad-records path. |
| 4 | System | Writes failure reason in journal. |
| 5 | System | Triggers notification. |
| 6 | Notification Service | Sends failure notification. |
| 7 | System | Records notification status in journal. |

### UI Outcome

Stakeholder sees:

- Batch ID
- Failed status
- Failure reason
- Bad-records reference, if available
- Notification status

### API Capability Needed Later

| API | Purpose |
|---|---|
| Store Bad Records | Store failed file or records. |
| Update Batch Status | Mark batch as failed. |
| Send Notification | Notify stakeholder. |
| Get Failure Details | Fetch failure reason and bad-records path. |

### Journal Events

| Event Type | Status |
|---|---|
| Basic Validation Failed | Basic Validation Failed |
| Bad Records Stored | Bad Records Stored |
| Notification Sent | Notification Sent |

---

## UC-008: Detect First Load

### Description

The system determines whether the current upload is the first successful load for the tenant and dataset.

### Primary Actor

System

### Goal

Handle the first load without incorrectly flagging schema drift.

### Trigger

Basic validation passes and schema check begins.

### Preconditions

- Current file schema can be extracted.
- Tenant and dataset are known.
- System can check previous successful load history.

### Main System Flow

| Step | Actor | Interaction |
|---|---|---|
| 1 | System | Extracts schema from current file header. |
| 2 | System | Searches for previous successful load for same tenant and dataset. |
| 3 | System | Determines no previous successful load exists. |
| 4 | System | Marks current upload as First Load Detected. |
| 5 | System | Continues to validation. |
| 6 | System | If validation succeeds, current schema becomes the initial reference. |
| 7 | System | Writes journal entry. |

### Success Outcome

File proceeds to validation.

### Important Rule

The first load shall not produce schema drift because there is no previous successful load for comparison.

### API Capability Needed Later

| API | Purpose |
|---|---|
| Get Previous Successful Load | Check if previous successful load exists. |
| Extract Current Schema | Extract schema from CSV header. |
| Write Journal Event | Record first load event. |

### Journal Events

| Event Type | Status |
|---|---|
| Schema Check Started | Schema Check In Progress |
| First Load Detected | First Load Detected |

---

## UC-009: Perform Previous-Load Schema Drift Check

### Description

The system compares the current uploaded file schema with the schema from the previous successful load.

### Primary Actor

System

### Goal

Detect schema drift before validation and processing continue.

### Trigger

Basic validation passes and previous successful load exists.

### Preconditions

- Current schema is extracted.
- Previous successful load schema is available.
- Tenant and dataset are known.

### Main System Flow

| Step | Actor | Interaction |
|---|---|---|
| 1 | System | Extracts current schema from uploaded CSV header. |
| 2 | System | Retrieves schema from most recent successful load. |
| 3 | System | Compares current schema with previous schema. |
| 4 | System | Identifies added columns, removed columns, renamed columns, or basic type changes if supported. |
| 5 | System | Determines whether schema drift exists. |
| 6 | System | Updates batch status. |
| 7 | System | Writes schema check result in journal. |

### Success Outcome

No schema drift detected; file proceeds to validation.

### Failure / Drift Outcome

Schema drift detected; processing stops or pauses.

### UI Data Produced

| Field | Description |
|---|---|
| current_columns | Columns in current upload. |
| previous_columns | Columns from previous successful load. |
| added_columns | Columns added in current upload. |
| removed_columns | Columns missing in current upload. |
| changed_columns | Columns with basic type changes, if available. |
| drift_detected | Yes or No. |

### API Capability Needed Later

| API | Purpose |
|---|---|
| Extract Schema | Extract schema from current uploaded file. |
| Get Previous Successful Schema | Retrieve schema from latest successful load. |
| Compare Schema | Compare current and previous schema. |
| Get Schema Drift Details | Retrieve schema drift details for UI. |

### Journal Events

| Event Type | Status |
|---|---|
| Schema Check Started | Schema Check In Progress |
| Schema Check Passed | Schema Check In Progress |
| Schema Drift Detected | Schema Drift Detected |

---

## UC-010: Handle Schema Drift

### Description

The system handles schema drift detected during comparison with previous successful load.

### Primary Actor

System

### Goal

Stop or pause processing, notify stakeholder or admin, and record drift details.

### Trigger

Schema drift is detected.

### Preconditions

- Current schema exists.
- Previous successful schema exists.
- Drift details are available.

### Main System Flow

| Step | Actor | Interaction |
|---|---|---|
| 1 | System | Marks batch as Schema Drift Detected. |
| 2 | System | Stops or pauses further processing. |
| 3 | System | Records drift details in journal. |
| 4 | System | Triggers schema drift notification. |
| 5 | Notification Service | Sends notification to stakeholder or admin. |
| 6 | System | Records notification status in journal. |
| 7 | UI | Shows schema drift status and differences. |

### UI Outcome

Stakeholder or admin sees:

- Batch ID
- Dataset name
- Schema drift status
- Previous schema columns
- Current schema columns
- Added columns
- Removed columns
- Changed columns, if available
- Notification status

### API Capability Needed Later

| API | Purpose |
|---|---|
| Get Schema Drift Details | Fetch drift comparison result. |
| Update Batch Status | Mark as Schema Drift Detected. |
| Send Notification | Notify stakeholder/admin. |
| Get Batch Status | Show current status in UI. |

### Journal Events

| Event Type | Status |
|---|---|
| Schema Drift Detected | Schema Drift Detected |
| Processing Stopped Due To Schema Drift | Schema Drift Detected |
| Notification Sent | Notification Sent |

---

## UC-011: Perform Simple Validation

### Description

The system performs simple validation checks after basic validation and schema check pass.

### Primary Actor

System

### Goal

Validate file content based on simple MVP checks.

### Trigger

Schema check passes or first load is detected.

### Preconditions

- Raw file exists.
- Basic validation passed.
- Schema drift is not detected.
- Tenant and dataset are known.

### Main System Flow

| Step | Actor | Interaction |
|---|---|---|
| 1 | System | Starts validation. |
| 2 | System | Applies configured simple validation checks. |
| 3 | System | Captures validation result. |
| 4 | System | Identifies failed records, if any. |
| 5 | System | Updates batch status. |
| 6 | System | Writes validation result in journal. |

### Example Validation Checks

| Validation | Description |
|---|---|
| Mandatory field check | Required fields should not be blank. |
| Null check | Selected fields should not be null. |
| Format check | Field should match basic format, such as email or date. |
| Value check | Numeric field should be within expected range. |
| Duplicate check | Selected field should not be duplicated in file. |

### Success Outcome

File is marked as Processed Successfully.

### Failure Outcome

Failed records or failed file are stored in bad-records storage.

### API Capability Needed Later

| API | Purpose |
|---|---|
| Trigger Validation | Start validation for batch. |
| Get Validation Result | Retrieve validation outcome. |
| Store Bad Records | Store failed records if validation fails. |
| Update Batch Status | Update file lifecycle status. |

### Journal Events

| Event Type | Status |
|---|---|
| Validation Started | Validation In Progress |
| Validation Passed | Processed Successfully |
| Validation Failed | Validation Failed |

---

## UC-012: Handle Validation Success

### Description

The system handles a file that passes validation.

### Primary Actor

System

### Goal

Mark file as successfully processed and notify stakeholder.

### Trigger

Simple validation passes.

### Preconditions

- Validation has completed.
- No schema drift exists.
- No validation failure exists.

### Main System Flow

| Step | Actor | Interaction |
|---|---|---|
| 1 | System | Stores processed file in tenant-specific processed storage. |
| 2 | System | Updates batch status to Processed Successfully. |
| 3 | System | Updates schema reference if this is the latest successful load. |
| 4 | System | Writes success event in journal. |
| 5 | System | Triggers success notification. |
| 6 | Notification Service | Sends notification. |
| 7 | UI | Shows processed status. |

### UI Outcome

Stakeholder sees:

- Batch ID
- Processed Successfully status
- Processed timestamp
- Processed file reference, if allowed
- Notification status

### API Capability Needed Later

| API | Purpose |
|---|---|
| Store Processed File | Store successfully processed file. |
| Update Successful Load Reference | Store latest successful schema reference. |
| Update Batch Status | Mark as processed successfully. |
| Send Notification | Notify stakeholder. |

### Journal Events

| Event Type | Status |
|---|---|
| Processed File Stored | Processed Successfully |
| Batch Processed Successfully | Processed Successfully |
| Latest Successful Schema Reference Updated | Processed Successfully |
| Notification Sent | Notification Sent |

---

## UC-013: Handle Validation Failure and Store Bad Records

### Description

The system handles validation failure by storing bad records or failed file and notifying the stakeholder.

### Primary Actor

System

### Goal

Preserve failed data, notify the user, and record failure details.

### Trigger

Validation fails.

### Preconditions

- Validation result is available.
- Failed records or failure reason are available.
- Tenant-specific bad-records storage exists.

### Main System Flow

| Step | Actor | Interaction |
|---|---|---|
| 1 | System | Marks batch as Validation Failed. |
| 2 | System | Identifies failed records or failed file. |
| 3 | System | Stores failed records or failed file in bad-records storage. |
| 4 | System | Creates bad-records reference path. |
| 5 | System | Writes failure details in journal. |
| 6 | System | Triggers notification. |
| 7 | Notification Service | Sends validation failure notification. |
| 8 | UI | Shows failure status and bad-records reference. |

### UI Outcome

Stakeholder sees:

- Batch ID
- Validation Failed status
- Failure reason
- Bad-records path or reference
- Notification status

### Storage Path Example

```text
/storage/{tenant_id}/bad-records/{dataset_name}/{batch_id}/failed_records.csv
```

### API Capability Needed Later

| API | Purpose |
|---|---|
| Store Bad Records | Store failed records or failed file. |
| Get Failure Details | Retrieve failure reason and bad-records path. |
| Update Batch Status | Mark validation failure. |
| Send Notification | Notify stakeholder. |

### Journal Events

| Event Type | Status |
|---|---|
| Validation Failed | Validation Failed |
| Bad Records Stored | Bad Records Stored |
| Notification Sent | Notification Sent |

---

## UC-014: Send Notification

### Description

The system sends notification to stakeholder or admin for important processing events.

### Primary Actor

Notification Service

### Supporting Actors

System, Stakeholder, Admin

### Goal

Inform user about file-processing outcome.

### Trigger

A notification-worthy event occurs.

### Notification Events

| Event | Recipient |
|---|---|
| File processed successfully | Stakeholder |
| Basic validation failed | Stakeholder |
| Schema drift detected | Stakeholder or Admin |
| Validation failed | Stakeholder |
| Bad records stored | Stakeholder |
| Technical processing failure | Stakeholder or Admin |

### Main System Flow

| Step | Actor | Interaction |
|---|---|---|
| 1 | System | Identifies notification event. |
| 2 | System | Prepares notification payload. |
| 3 | System | Sends request to Notification Service. |
| 4 | Notification Service | Sends notification. |
| 5 | Notification Service | Returns success or failure status. |
| 6 | System | Records notification status in journal. |

### Notification Payload

| Field | Description |
|---|---|
| batch_id | Batch ID of uploaded file. |
| tenant_name | Tenant or stakeholder name. |
| dataset_name | Dataset name. |
| file_name | Uploaded file name. |
| status | Processing status. |
| failure_reason | Failure reason, if applicable. |
| bad_records_reference | Bad-records path or reference, if applicable. |
| schema_drift_summary | Schema drift summary, if applicable. |
| event_timestamp | Notification event timestamp. |

### API Capability Needed Later

| API | Purpose |
|---|---|
| Send Notification | Send processing notification. |
| Get Notification Status | Retrieve notification result. |
| Update Journal | Record notification status. |

### Journal Events

| Event Type | Status |
|---|---|
| Notification Requested | Current status remains unchanged |
| Notification Sent | Notification Sent |
| Notification Failed | Current status remains unchanged |

---

## UC-015: View Upload Processing Status

### Description

Stakeholder views the current processing status of an uploaded file.

### Primary Actor

Stakeholder

### Goal

Allow stakeholder to track file-processing progress and outcome.

### Trigger

Stakeholder opens status page or clicks batch ID.

### Preconditions

- Batch ID exists.
- Stakeholder has access to tenant or dataset.

### Main User Interaction Flow

| Step | Actor | Interaction |
|---|---|---|
| 1 | Stakeholder | Opens upload history or status page. |
| 2 | Stakeholder | Selects a batch ID. |
| 3 | UI | Requests batch status. |
| 4 | System | Returns current lifecycle status. |
| 5 | UI | Displays status summary. |
| 6 | Stakeholder | Opens details if required. |

### UI Status Summary

| Field | Description |
|---|---|
| batch_id | Batch identifier. |
| dataset_name | Dataset name. |
| file_name | Uploaded file name. |
| uploaded_at | Upload timestamp. |
| current_status | Current lifecycle status. |
| last_updated_at | Latest status update timestamp. |
| failure_reason | Failure reason, if applicable. |
| bad_records_reference | Bad-records path, if applicable. |
| schema_drift_detected | Yes or No. |

### API Capability Needed Later

| API | Purpose |
|---|---|
| Get Batch Status | Retrieve current processing status. |
| Get Batch Summary | Retrieve file and processing summary. |

### Journal Events

Viewing status does not need to create processing journal events.

---

## UC-016: View Failure and Bad-Records Details

### Description

Stakeholder views failure details and bad-records reference for a failed upload.

### Primary Actor

Stakeholder

### Goal

Allow stakeholder to understand why the file failed and where bad records are stored.

### Trigger

Stakeholder clicks a failed batch.

### Preconditions

- Batch exists.
- Batch status is failed.
- Failure details exist.
- Stakeholder has access to tenant or dataset.

### Main User Interaction Flow

| Step | Actor | Interaction |
|---|---|---|
| 1 | Stakeholder | Opens failed batch. |
| 2 | UI | Fetches failure details. |
| 3 | System | Returns failure reason and bad-records reference. |
| 4 | UI | Displays failure summary. |
| 5 | Stakeholder | Views bad-records reference. |

### UI Data Needed

| Field | Description |
|---|---|
| batch_id | Batch identifier. |
| failure_stage | Stage where failure occurred. |
| failure_reason | Failure reason. |
| failed_record_count | Optional count of failed records. |
| bad_records_path | Bad-records reference. |
| notification_status | Notification status. |

### API Capability Needed Later

| API | Purpose |
|---|---|
| Get Failure Details | Retrieve failure reason and bad-records reference. |
| Get Bad Records Reference | Retrieve location of failed file or records. |

### Journal Events

Viewing failure details does not need to create processing journal events.

---

## UC-017: View Processing Journal for Batch

### Description

Stakeholder or admin views the full processing journal for a specific batch.

### Primary Actor

Stakeholder / Admin

### Goal

Provide end-to-end traceability for an uploaded file.

### Trigger

User opens journal view for a batch.

### Preconditions

- Batch ID exists.
- Journal entries exist.
- User has access to the tenant or admin role.

### Main User Interaction Flow

| Step | Actor | Interaction |
|---|---|---|
| 1 | User | Opens batch details page. |
| 2 | User | Clicks View Processing Journal. |
| 3 | UI | Requests journal events for batch ID. |
| 4 | System | Returns ordered journal events. |
| 5 | UI | Displays event timeline. |

### UI Journal Timeline

| Field | Description |
|---|---|
| event_timestamp | Time of event. |
| event_type | Type of event. |
| previous_status | Previous status. |
| current_status | Current status. |
| event_details | Details of event. |
| failure_reason | Failure reason, if applicable. |
| bad_records_path | Bad-records path, if applicable. |
| notification_status | Notification status, if applicable. |

### API Capability Needed Later

| API | Purpose |
|---|---|
| Get Batch Journal | Retrieve all journal events for a batch. |

### Journal Events

Viewing journal does not need to create processing journal events.

---

## UC-018: Search Upload History

### Description

Admin searches upload history across tenants.

### Primary Actor

Admin

### Goal

Allow admin to monitor platform activity and investigate issues.

### Trigger

Admin opens admin dashboard.

### Preconditions

- Admin has platform access.
- Upload history exists.

### Main User Interaction Flow

| Step | Actor | Interaction |
|---|---|---|
| 1 | Admin | Opens Admin Dashboard. |
| 2 | UI | Displays search filters. |
| 3 | Admin | Filters by tenant, dataset, status, batch ID, file name, or date. |
| 4 | UI | Requests filtered upload history. |
| 5 | System | Returns matching batches. |
| 6 | UI | Displays results table. |
| 7 | Admin | Opens batch details if required. |

### Search Filters

| Filter | Description |
|---|---|
| tenant_id | Filter by tenant. |
| dataset_name | Filter by dataset. |
| batch_id | Filter by batch. |
| file_name | Filter by file name. |
| status | Filter by lifecycle status. |
| date_range | Filter by upload or event date. |

### API Capability Needed Later

| API | Purpose |
|---|---|
| Search Upload Batches | Search uploads using filters. |
| Get Batch Details | Retrieve details for selected batch. |

### Journal Events

Admin search does not need to create processing journal events.

---

## UC-019: Review Schema Drift Events

### Description

Admin reviews schema drift events across tenants or for a selected tenant.

### Primary Actor

Admin

### Goal

Allow admin to identify and review files stopped due to schema drift.

### Trigger

Admin selects Schema Drift Events in admin dashboard.

### Preconditions

- Admin has access.
- One or more schema drift events exist.

### Main User Interaction Flow

| Step | Actor | Interaction |
|---|---|---|
| 1 | Admin | Opens Schema Drift Events page. |
| 2 | UI | Displays list of drift events. |
| 3 | Admin | Selects a schema drift event. |
| 4 | UI | Fetches schema drift details. |
| 5 | System | Returns previous schema, current schema, and differences. |
| 6 | UI | Displays schema comparison. |

### UI Data Needed

| Field | Description |
|---|---|
| batch_id | Batch identifier. |
| tenant_id | Tenant identifier. |
| dataset_name | Dataset name. |
| previous_schema | Previous successful schema. |
| current_schema | Current uploaded schema. |
| added_columns | Added columns. |
| removed_columns | Removed columns. |
| changed_columns | Changed columns, if available. |
| event_timestamp | Drift detection timestamp. |

### API Capability Needed Later

| API | Purpose |
|---|---|
| Search Schema Drift Events | Retrieve drift events. |
| Get Schema Drift Details | Retrieve detailed drift comparison. |

### Journal Events

Reviewing schema drift does not need to create processing journal events.

---

## UC-020: Review Failed Uploads

### Description

Admin reviews failed uploads across tenants.

### Primary Actor

Admin

### Goal

Allow admin to monitor and investigate failed files.

### Trigger

Admin selects Failed Uploads in admin dashboard.

### Preconditions

- Admin has access.
- Failed uploads exist.

### Main User Interaction Flow

| Step | Actor | Interaction |
|---|---|---|
| 1 | Admin | Opens Failed Uploads page. |
| 2 | UI | Displays failed upload list. |
| 3 | Admin | Filters by tenant, dataset, failure reason, or date. |
| 4 | Admin | Opens a failed batch. |
| 5 | UI | Displays failure details and bad-records reference. |
| 6 | Admin | Opens processing journal if needed. |

### UI Data Needed

| Field | Description |
|---|---|
| batch_id | Batch identifier. |
| tenant_id | Tenant identifier. |
| dataset_name | Dataset name. |
| file_name | File name. |
| failure_stage | Stage where failure occurred. |
| failure_reason | Failure reason. |
| bad_records_path | Bad-records path. |
| failed_at | Failure timestamp. |
| notification_status | Notification status. |

### API Capability Needed Later

| API | Purpose |
|---|---|
| Search Failed Uploads | Retrieve failed upload list. |
| Get Failure Details | Retrieve failure details. |
| Get Batch Journal | Retrieve journal timeline. |

### Journal Events

Reviewing failed uploads does not need to create processing journal events.

---

## UC-021: Handle Duplicate Upload

### Description

The system optionally detects duplicate uploads using checksum or file metadata.

### Primary Actor

System

### Goal

Avoid accidental duplicate processing if duplicate detection is enabled.

### Trigger

Stakeholder uploads a file.

### Preconditions

- Duplicate detection is enabled.
- File checksum or comparable metadata is available.

### Main System Flow

| Step | Actor | Interaction |
|---|---|---|
| 1 | System | Calculates file checksum. |
| 2 | System | Searches previous uploads for same tenant and dataset. |
| 3 | System | Finds matching checksum or file metadata. |
| 4 | System | Applies configured duplicate behavior. |
| 5 | System | Records duplicate check result in journal. |

### Possible MVP Behaviors

| Behavior | Description |
|---|---|
| Allow duplicate | System processes duplicate as a new batch. |
| Warn only | System warns user but allows upload. |
| Reject duplicate | System rejects duplicate upload. |

### UI Data Needed

| Field | Description |
|---|---|
| duplicate_detected | Yes or No. |
| previous_batch_id | Existing matching batch, if found. |
| duplicate_action | Allowed, warned, or rejected. |

### API Capability Needed Later

| API | Purpose |
|---|---|
| Check Duplicate Upload | Check if same file was uploaded earlier. |
| Get Duplicate Details | Retrieve previous matching batch details. |

### Journal Events

| Event Type | Status |
|---|---|
| Duplicate Check Performed | Current status remains unchanged |
| Duplicate Upload Detected | Current status depends on configured behavior |

---

## UC-022: Handle Technical Processing Failure

### Description

The system handles unexpected technical failures during processing.

### Primary Actor

System

### Goal

Ensure failures are recorded, users are notified, and processing remains traceable.

### Trigger

A technical error occurs during storage, validation, schema check, notification, or journal writing.

### Preconditions

- Batch ID exists.
- Processing has started.

### Main System Flow

| Step | Actor | Interaction |
|---|---|---|
| 1 | System | Detects technical failure. |
| 2 | System | Marks batch as Processing Failed. |
| 3 | System | Captures failure reason and failure stage. |
| 4 | System | Writes failure event in journal if journal is available. |
| 5 | System | Sends notification to stakeholder or admin where possible. |
| 6 | UI | Shows processing failed status. |

### UI Outcome

User sees:

- Batch ID
- Processing Failed status
- Failure stage
- Failure reason if available
- Notification status

### API Capability Needed Later

| API | Purpose |
|---|---|
| Update Batch Status | Mark batch as Processing Failed. |
| Write Journal Event | Record technical failure. |
| Send Notification | Notify user or admin. |
| Get Failure Details | Retrieve failure details. |

### Journal Events

| Event Type | Status |
|---|---|
| Technical Failure Detected | Processing Failed |
| Notification Sent | Notification Sent |

---

# 10. Screen-Level Interaction Summary

## 10.1 Stakeholder Screens

| Screen | Main Purpose | Primary Actions |
|---|---|---|
| Tenant Workspace | Select tenant and view datasets. | Select tenant, select dataset. |
| Dataset Upload Page | Upload CSV file for selected dataset. | Choose file, upload file. |
| Upload Confirmation Page | Confirm upload and show batch ID. | View batch status. |
| Processing Status Page | Track lifecycle status of uploaded file. | Refresh status, open details. |
| Upload History Page | View previous uploads. | Filter, search, open batch. |
| Failure Details Page | View failure reason and bad-records reference. | View bad-records path, view journal. |
| Schema Drift Details Page | View schema difference. | View previous schema, current schema, drift summary. |
| Processing Journal Page | View event timeline for a batch. | Review lifecycle events. |

---

## 10.2 Admin Screens

| Screen | Main Purpose | Primary Actions |
|---|---|---|
| Admin Dashboard | Monitor uploads across tenants. | Search, filter, open batch. |
| Upload History Admin View | Review all uploads. | Filter by tenant, dataset, status, date. |
| Failed Uploads View | Review failed files. | Open failure details, view journal. |
| Schema Drift Events View | Review schema drift cases. | View schema differences. |
| Journal Search View | Search processing journal events. | Search by batch, tenant, dataset, status. |

---

# 11. UI Components Needed Later

| Component | Description |
|---|---|
| Tenant Selector | Allows user to select tenant workspace. |
| Dataset Selector | Allows user to select dataset for upload. |
| File Upload Component | Allows user to choose and upload CSV file. |
| Upload Progress Indicator | Shows upload progress. |
| Batch Summary Card | Shows batch ID, file name, dataset, and current status. |
| Lifecycle Status Timeline | Shows processing steps and current status. |
| Failure Summary Panel | Shows failure stage and reason. |
| Bad Records Reference Panel | Shows location or reference to bad records. |
| Schema Drift Comparison Table | Shows previous schema vs current schema. |
| Journal Timeline | Shows ordered journal events. |
| Search Filter Panel | Allows admin filtering by tenant, dataset, status, date. |
| Notification Status Badge | Shows whether notification was sent or failed. |

---

# 12. API Design Inputs From Use Cases

The following API groups will likely be required later.

## 12.1 Tenant and Dataset APIs

| API Capability | Description |
|---|---|
| Get User Context | Get user identity, role, and tenant access. |
| Get Tenants | Get tenants accessible to user. |
| Get Tenant Details | Get selected tenant details. |
| Get Datasets | Get datasets available under tenant. |
| Get Dataset Details | Get dataset-specific upload details. |

---

## 12.2 Upload APIs

| API Capability | Description |
|---|---|
| Create Upload Batch | Create batch ID and metadata before file upload. |
| Upload File | Upload file to tenant-specific raw storage. |
| Get Upload Batch | Retrieve batch details. |
| Get Upload Status | Retrieve current batch status. |
| Search Uploads | Search upload history. |

---

## 12.3 Validation APIs

| API Capability | Description |
|---|---|
| Trigger Basic Validation | Start basic file validation. |
| Get Basic Validation Result | Retrieve basic validation result. |
| Trigger Simple Validation | Start simple validation. |
| Get Validation Result | Retrieve validation result. |
| Get Failure Details | Retrieve failure reason and stage. |

---

## 12.4 Schema APIs

| API Capability | Description |
|---|---|
| Extract Current Schema | Extract schema from uploaded file. |
| Get Previous Successful Schema | Get schema from most recent successful load. |
| Compare Schema | Compare current and previous schema. |
| Get Schema Drift Details | Retrieve drift details for UI. |
| Get Latest Successful Load Summary | Retrieve previous successful load summary. |

---

## 12.5 Bad Records APIs

| API Capability | Description |
|---|---|
| Store Bad Records | Store failed records or failed file. |
| Get Bad Records Reference | Retrieve bad-records storage reference. |
| Get Bad Records Summary | Retrieve failure summary and bad-records metadata. |

---

## 12.6 Journal APIs

| API Capability | Description |
|---|---|
| Write Journal Event | Write lifecycle event. |
| Get Batch Journal | Retrieve journal events for batch. |
| Search Journal Events | Search journal events by filter. |

---

## 12.7 Notification APIs

| API Capability | Description |
|---|---|
| Send Notification | Send notification for processing event. |
| Get Notification Status | Retrieve notification success or failure. |
| Record Notification Result | Store notification result in journal. |

---

# 13. Status Model for UI and APIs

| Status | Display Label | Terminal Status |
|---|---|---|
| Uploaded | Uploaded | No |
| Raw File Stored | Raw File Stored | No |
| Basic Validation In Progress | Basic Validation In Progress | No |
| Basic Validation Failed | Basic Validation Failed | Yes |
| Schema Check In Progress | Schema Check In Progress | No |
| First Load Detected | First Load Detected | No |
| Schema Drift Detected | Schema Drift Detected | Yes for MVP, unless later approval flow is added |
| Validation In Progress | Validation In Progress | No |
| Validation Failed | Validation Failed | Yes |
| Bad Records Stored | Bad Records Stored | No or Yes depending on final failure flow |
| Processed Successfully | Processed Successfully | Yes |
| Notification Sent | Notification Sent | No |
| Processing Failed | Processing Failed | Yes |

---

# 14. Journal Event Model for UI and APIs

| Event Type | Description |
|---|---|
| Batch Created | Batch ID created for uploaded file. |
| Upload Accepted | File upload accepted. |
| Raw File Stored | Raw file stored in tenant-specific storage. |
| Basic Validation Started | Basic validation started. |
| Basic Validation Passed | Basic validation completed successfully. |
| Basic Validation Failed | Basic validation failed. |
| Schema Check Started | Schema comparison started. |
| First Load Detected | No previous successful load exists. |
| Previous Successful Schema Retrieved | Previous schema retrieved for comparison. |
| Schema Check Passed | No schema drift detected. |
| Schema Drift Detected | Schema drift detected. |
| Validation Started | Simple validation started. |
| Validation Passed | File passed validation. |
| Validation Failed | File failed validation. |
| Bad Records Stored | Failed file or records stored. |
| Processed File Stored | Processed file stored. |
| Batch Processed Successfully | File processing completed successfully. |
| Notification Requested | Notification request created. |
| Notification Sent | Notification sent successfully. |
| Notification Failed | Notification failed. |
| Technical Failure Detected | Technical failure occurred during processing. |

---

# 15. User Interaction Acceptance Criteria

## 15.1 Stakeholder Upload Journey

| Acceptance Criteria ID | Acceptance Criteria |
|---|---|
| AC-UI-001 | Stakeholder can select a tenant workspace. |
| AC-UI-002 | Stakeholder can select a dataset. |
| AC-UI-003 | Stakeholder can upload a CSV file. |
| AC-UI-004 | Stakeholder can see the generated batch ID after upload. |
| AC-UI-005 | Stakeholder can view the current processing status of the uploaded file. |
| AC-UI-006 | Stakeholder can view success status when file is processed successfully. |
| AC-UI-007 | Stakeholder can view failure reason when processing fails. |
| AC-UI-008 | Stakeholder can view bad-records reference when bad records are stored. |
| AC-UI-009 | Stakeholder can view schema drift details when schema drift is detected. |
| AC-UI-010 | Stakeholder can view processing journal timeline for a batch. |

---

## 15.2 Admin Journey

| Acceptance Criteria ID | Acceptance Criteria |
|---|---|
| AC-ADMIN-001 | Admin can view upload history across tenants. |
| AC-ADMIN-002 | Admin can search uploads by tenant, dataset, batch ID, status, file name, and date. |
| AC-ADMIN-003 | Admin can view failed uploads. |
| AC-ADMIN-004 | Admin can view schema drift events. |
| AC-ADMIN-005 | Admin can view bad-records references. |
| AC-ADMIN-006 | Admin can view processing journal entries for a selected batch. |
| AC-ADMIN-007 | Admin can view notification status. |

---

# 16. Suggested UI Navigation Structure

```text
Home
  └── Tenant Workspace
        ├── Dataset List
        │     └── Upload CSV
        │           └── Upload Confirmation
        │                 └── Processing Status
        │                       ├── Failure Details
        │                       ├── Schema Drift Details
        │                       └── Processing Journal
        │
        └── Upload History
              └── Batch Details
                    ├── Failure Details
                    ├── Schema Drift Details
                    └── Processing Journal

Admin
  ├── Upload History
  ├── Failed Uploads
  ├── Schema Drift Events
  ├── Journal Search
  └── Batch Details
        ├── Failure Details
        ├── Schema Drift Details
        └── Processing Journal
```

---

# 17. Final Interaction Design Summary

The MVP user interaction design should focus on a simple and traceable file onboarding experience.

The stakeholder journey should be:

```text
Select tenant
  → Select dataset
  → Upload CSV
  → Receive batch ID
  → Track processing status
  → View success, failure, schema drift, or bad-records details
  → View processing journal if needed
```

The admin journey should be:

```text
Open admin dashboard
  → Search uploads
  → Review failed files
  → Review schema drift events
  → Open batch details
  → View processing journal
  → Investigate bad-records reference or notification status
```

The system journey should be:

```text
Create batch
  → Store raw file
  → Validate basic file structure
  → Check schema drift against previous successful load
  → Perform simple validation
  → Store processed file or bad records
  → Send notification
  → Write all major events to processing journal
```

The most important design principle for UI and API development is that every user-visible status should be backed by a processing journal event.

The processing journal should become the central source of truth for traceability in the MVP.