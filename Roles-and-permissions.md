This page contains an overview of the Roles and their related Permissions. A User can have multiple Roles. See [[Actors]] for the types of Users.

The following roles will be created by default:

- View: meant for Portal Users who are allowed to view only and cannot perform any actions.
- Field Validation: allows Users to use the Aid Worker App.
- Run Program: meant for Portal Users who should be able to 'run a program', meaning to do actions necessary, but not necessarily see PII.
- Handle Personally Identifiable Information (PII): meant for Portal Users who should be able to see all information of People Affected.
- Administrator: meant for "technical IT people" who can do everything, including calling functions via the API for which no UI currently exists.

## Available features in 121-system

- Below is a list of features in 121, divided by interface and page and their corresponding permissions and default roles access.
- Underneath that is a list of all available permissions in 121, including a more detailed description.
- NOTE: The administrator role is omitted in the overviews because it has all permissions mentioned.

### Features in 121 Portal

##### Dashboard

| Features                  | Permission         | View | Field Validation | Run Program | Handle PII |
| ------------------------- | ------------------ | ---- | ---------------- | ----------- | ---------- |
| See data in table         | ProgramMetricsREAD | v    |                  | v           | v          |
| See payment data in table | PaymentREAD        | v    |                  | v           | v          |

##### Aidworkers

| Features               | Permission(s)                           | View | Field Validation | Run Program | Handle PII |
| ---------------------- | --------------------------------------- | ---- | ---------------- | ----------- | ---------- |
| See current aidworkers | ProgramMetricsREAD                      | v    |                  | v           | v          |
| Add new aidworkers     | AidWorkerCREATE, AidWorkerProgramUPDATE |      |                  | v           |            |
| Delete aidworkers      | AidWorkerDELETE                         |      |                  | v           |            |

##### Design

| Features              | Permission(s)      | View | Field Validation | Run Program | Handle PII |
| --------------------- | ------------------ | ---- | ---------------- | ----------- | ---------- |
| See program details   | ProgramMetricsREAD | v    |                  | v           | v          |
| Open for registration | ProgramPhaseUPDATE |      |                  | v           |            |

##### Registration & Validation

| Features                        | Permission(s)                                      | View | Field Validation | Run Program | Handle PII |
| ------------------------------- | -------------------------------------------------- | ---- | ---------------- | ----------- | ---------- |
| Import PAs                      | RegistrationCREATE, RegistrationImportTemplateREAD |      |                  | v           | v          |
| Import registrations            | RegistrationCREATE, RegistrationImportTemplateREAD |      |                  | v           | v          |
| Export PAs                      | RegistrationPersonalEXPORT                         |      |                  |             | v          |
| Export Selected for validation  | RegistrationPersonalEXPORT                         |      |                  |             | v          |
| Move to inclusion               | ProgramPhaseUPDATE                                 |      |                  | v           |            |
| Change Allow new registrations  | ProgramUPDATE                                      |      |                  | v           |            |
| Invite for registration         | RegistrationStatusInvitedUPDATE                    |      |                  |             | v          |
| Mark as no longer eligible      | RegistrationStatusNoLongerEligibleUPDATE           |      |                  |             | v          |
| Select for validation           | RegistrationStatusSelectedForValidationUPDATE      |      |                  |             | v          |
| Send message to PAs             | RegistrationNotificationCREATE                     |      |                  | v           | v          |
| Delete PA                       | RegistrationDELETE                                 |      |                  | v           | v          |
| See PA table                    | RegistrationREAD                                   | v    |                  | v           | v          |
| See PA table incl. PII          | RegistrationPersonalREAD                           | v    |                  |             | v          |
| Open detailed info per PA popup | RegistrationPersonalREAD                           | v    |                  |             | v          |
| Change PA custom attributes     | RegistrationAttributeUPDATE                        |      | v                | v           | v          |
| Change PA details from popup    | RegistrationPersonalUPDATE                         |      | v                |             | v          |

##### Inclusion

| Features                     | Permission(s)                    | View | Field Validation | Run Program | Handle PII |
| ---------------------------- | -------------------------------- | ---- | ---------------- | ----------- | ---------- |
| Include in program           | RegistrationStatusIncludedUPDATE |      |                  | v           | v          |
| Send message to PAs          | RegistrationNotificationCREATE   |      |                  | v           | v          |
| See PA table                 | RegistrationREAD                 | v    |                  | v           | v          |
| See PA table incl. PII       | RegistrationPersonalREAD         | v    |                  |             | v          |
| Change PA custom attributes  | RegistrationAttributeUPDATE      |      | v                | v           | v          |
| Change PA details from popup | RegistrationPersonalUPDATE       |      | v                |             | v          |
| Move to Review inclusion     | ProgramPhaseUPDATE               |      |                  | v           |            |

##### Review Inclusion

| Features                     | Permission(s)                    | View | Field Validation | Run Program | Handle PII |
| ---------------------------- | -------------------------------- | ---- | ---------------- | ----------- | ---------- |
| Export list of duplicates    | RegistrationPersonalEXPORT       |      |                  |             | v          |
| Export inclusion list        | RegistrationPersonalEXPORT       |      |                  |             | v          |
| Include in program           | RegistrationStatusIncludedUPDATE |      |                  | v           | v          |
| Reject from program          | RegistrationStatusRejectedUPDATE |      |                  | v           | v          |
| Send message to PAs          | RegistrationNotificationCREATE   |      |                  | v           | v          |
| See PA table                 | RegistrationREAD                 | v    |                  | v           | v          |
| See PA table incl. PII       | RegistrationPersonalREAD         | v    |                  |             | v          |
| Change PA custom attributes  | RegistrationAttributeUPDATE      |      | v                | v           | v          |
| Change PA details from popup | RegistrationPersonalUPDATE       |      | v                |             | v          |
| Move to payment              | ProgramPhaseUPDATE               |      |                  | v           |            |

##### Payment

| Features                     | Permission(s)                                                   | View | Field Validation | Run Program | Handle PII |
| ---------------------------- | --------------------------------------------------------------- | ---- | ---------------- | ----------- | ---------- |
| See payment data             | PaymentTransactionREAD                                          | v    |                  | v           | v          |
| Include in program           | RegistrationStatusIncludedUPDATE                                |      |                  | v           | v          |
| Reject from program          | RegistrationStatusRejectedUPDATE                                |      |                  | v           | v          |
| Send message to PAs          | RegistrationNotificationCREATE                                  |      |                  | v           | v          |
| Export Report                | RegistrationPersonalEXPORT, PaymentREAD, PaymentTransactionREAD |      |                  |             | v          |
| Do payment                   | PaymentREAD, PaymentCREATE, PaymentTransactionREAD              |      |                  | v           | v          |
| See PA table                 | RegistrationREAD                                                | v    |                  | v           | v          |
| See PA table incl. PII       | RegistrationPersonalREAD                                        | v    |                  |             | v          |
| Change PA custom attributes  | RegistrationAttributeUPDATE                                     |      | v                | v           | v          |
| Change PA details from popup | RegistrationPersonalUPDATE                                      |      | v                |             | v          |
| Move to evaluation           | ProgramPhaseUPDATE                                              |      |                  | v           |            |

##### Evaluation

N.A.

### Features in Aid Worker App

##### Validation

| Features                 | Permission(s)                                                        | View | Field Validation | Run Program | Handle PII |
| ------------------------ | -------------------------------------------------------------------- | ---- | ---------------- | ----------- | ---------- |
| Download validation data | RegistrationPersonalForValidationREAD                                |      | v                |             |            |
| Find PA by QR-code       | RegistrationReferenceIdSEARCH, RegistrationPersonalForValidationREAD |      | v                |             |            |
| Find PA by phonenumber   | RegistrationPersonalSEARCH, RegistrationPersonalForValidationREAD    |      | v                |             |            |
| Upload validation data   | RegistrationPersonalUPDATE, RegistrationAttributeUPDATE              |      | v                |             | v          |

##### Account

| Features        | Permission(s) | View | Field Validation | Run Program | Handle PII |
| --------------- | ------------- | ---- | ---------------- | ----------- | ---------- |
| Change password | N.A.          |      | v                |             |            |

### Features for functions called via API

| Features                    | Permission(s)                | View | Field Validation | Run Program | Handle PII |
| --------------------------- | ---------------------------- | ---- | ---------------- | ----------- | ---------- |
| Create User                 | AidworkerCREATE              |      |                  | v           |            |
| Export monitoring data      | ProgramMetricsREAD           | v    |                  | v           | v          |
| Update program questions    | ProgramQuestionUPDATE        |      |                  |             |            |
| Update custom attributes    | ProgramCustomAttributeUPDATE |      |                  |             |            |
| Update instance data        | InstanceUPDATE               |      |                  | v           |            |
| Update FSP questions        | FspAttributeUPDATE           |      |                  |             |            |
| Update FSP                  | FspUPDATE                    |      |                  |             |            |
| Read roles with permissions | RoleREAD                     |      |                  |             |            |
| Create new user role        | RoleCREATE                   |      |                  |             |            |
| Update existing user role   | RoleUPDATE                   |      |                  |             |            |
| Delete existing user role   | RoleDELETE                   |      |                  |             |            |

---

## All available permissions in 121-system

Below this table, you can find a description per permission

| Permission                                    | View | Field Validation | Run Program | Handle PII | Administrator |
| --------------------------------------------- | ---- | ---------------- | ----------- | ---------- | ------------- |
| InstanceUPDATE                                |      |                  | v           |            | v             |
| ProgramCREATE                                 |      |                  | v           |            | v             |
| ProgramUPDATE                                 |      |                  | v           |            | v             |
| ProgramAllREAD                                | v    |                  | v           | v          | v             |
| ProgramPhaseUPDATE                            |      |                  | v           |            | v             |
| ProgramQuestionUPDATE                         |      |                  |             |            | v             |
| ProgramCustomAttributeUPDATE                  |      |                  |             |            | v             |
| ProgramMetricsREAD                            | v    |                  | v           | v          | v             |
| FspUPDATE                                     |      |                  |             | v          | v             |
| FspAttributeUPDATE                            |      |                  |             |            | v             |
| PaymentREAD                                   | v    |                  | v           | v          | v             |
| PaymentCREATE                                 |      |                  | v           | v          | v             |
| PaymentFspInstructionREAD                     |      |                  |             | v          | v             |
| PaymentTransactionREAD                        | v    |                  | v           | v          | v             |
| PaymentVoucherREAD                            | v    |                  | v           | v          | v             |
| PaymentVoucherInstructionUPDATE               |      |                  |             |            | v             |
| RegistrationREAD                              | v    |                  | v           | v          | v             |
| RegistrationCREATE                            |      |                  | v           | v          | v             |
| RegistrationDELETE                            |      |                  | v           | v          | v             |
| RegistrationAttributeUPDATE                   |      | v                | v           | v          | v             |
| RegistrationReferenceIdSEARCH                 |      | v                |             |            | v             |
| RegistrationFspREAD                           |      | v                |             |            | v             |
| RegistrationFspUPDATE                         |      |                  |             | v          | v             |
| RegistrationNotificationREAD                  | v    |                  |             | v          | v             |
| RegistrationNotificationCREATE                |      |                  | v           | v          | v             |
| RegistrationPersonalREAD                      | v    |                  |             | v          | v             |
| RegistrationPersonalForValidationREAD         |      | v                |             |            | v             |
| RegistrationPersonalEXPORT                    |      |                  |             | v          | v             |
| RegistrationPersonalSEARCH                    |      | v                |             | v          | v             |
| RegistrationPersonalUPDATE                    |      | v                |             | v          | v             |
| RegistrationStatusSelectedForValidationUPDATE |      |                  | v           |            | v             |
| RegistrationStatusNoLongerEligibleUPDATE      |      |                  |             | v          | v             |
| RegistrationStatusIncludedUPDATE              |      |                  | v           | v          | v             |
| RegistrationStatusRejectedUPDATE              |      |                  | v           | v          | v             |
| RegistrationStatusInclusionEndedUPDATE        |      |                  | v           | v          | v             |
| RegistrationStatusInvitedUPDATE               |      |                  |             | v          | v             |
| RegistrationImportTemplateREAD                |      |                  | v           | v          | v             |
| ActionREAD                                    | v    |                  | v           | v          | v             |
| ActionCREATE                                  |      |                  | v           | v          | v             |
| AidWorkerCREATE                               |      |                  | v           |            | v             |
| AidWorkerDELETE                               |      |                  | v           |            | v             |
| AidWorkerProgramUPDATE                        |      |                  | v           |            | v             |
| RoleREAD                                      |      |                  |             |            | v             |
| RoleCREATE                                    |      |                  |             |            | v             |
| RoleUPDATE                                    |      |                  |             |            | v             |
| RoleDELETE                                    |      |                  |             |            | v             |

### Instances

- InstanceUPDATE: Update instance

### Programs

- ProgramCREATE: Create a program
- ProgramUPDATE: Update a program
- ProgramAllREAD: Read overview of all programs
- ProgramPhaseUPDATE: Update specific phase of program. (For example: Move to next phase)
- ProgramQuestionUPDATE: Update program questions (as asked in PA-app)
- ProgramCustomAttributesUPDATE: Update custom attributes of program
- ProgramMetricsREAD: Read program date for metrics/export

### Financial service Provider(s)

- FspUPDATE: Update a FSP (Financial Service Provider)
- FspAttributeUPDATE: Update FSP attributes

### Payment(s)

- PaymentREAD: Read payment(s)
- PaymentCREATE: Create payment instruction for FSP
- PaymentFspInstructionREAD: Read payments instructions for past payment to post in Financial Service Provider Portal
- PaymentTransactionREAD: Read single or all transaction(s)

### Payment(s) - Voucher(s) - (only applicable for programs with voucher-support)

- PaymentVoucherREAD: Read balance of voucher & export voucher
- PaymentVoucherInstructionUPDATE: Update voucher instructions

### Registration(s)

- RegistrationREAD: Read all People Affected for program EXCLUDING personal data
- RegistrationCREATE: Create set of registered PA's (import) & create set of PA's to invite (import)
- RegistrationDELETE: Delete registrations
- RegistrationAttributeUPDATE: Update attribute for registration
- RegistrationReferenceIdSEARCH: Read reference ID by QR code
- RegistrationFspREAD: Read FSP and attributes
- RegistrationFspUPDATE: Update specific FSP and attributes
- RegistratonNotificationREAD: Read message history
- RegistratonNotificationCREATE: Create (and send) message to list of registrations

### Registration(s) - Personal

- RegistrationPersonalREAD: Read all People Affected for program INCLUDING personal data & get note for registration
- RegistrationPersonalForValidationREAD: Read registration with prefilled answers & download all program answers
- RegistrationPersonalEXPORT: Read a list of people for export
- RegistrationPersonalSEARCH: Read registration by name and/or phone number for PM and Field Validation
- RegistrationPersonalUPDATE: Update note for registration & issue validation

### Registration(s) - Status

- RegistrationStatusSelectedForValidationUPDATE: Update set of People Affected to Selected for validation
- RegistrationStatusNoLongerEligibleUPDATE: Update set of People Affected to No longer eligible
- RegistrationStatusIncludedUPDATE: Update set of People Affected to Included
- RegistrationStatusRejectedUPDATE: Update set of People Affected to Rejected
- RegistrationStatusInclusionEndedUPDATE: Update set of People Affected to Inclusion ended
- RegistrationStatusInvitedUPDATE: Update set of PAs to Invited for registration

### Registration(s) - Import

- RegistrationImportTemplateREAD: Read a CSV template for importing registrations

### Action(s)

- ActionREAD: Read when certain actions were last taken in 121-portal
- ActionCREATE: Save time of action taken in 121-portal

### User(s)

- AidWorkerCREATE: Create new Aid worker user
- AidWorkerDELETE: Delete an Aid worker
- AidWorkerProgramUPDATE: Update Aid worker to assign to program

### Role(s)

- RoleREAD: Read user roles with corresponding permissions
- RoleCREATE: Create new user role
- RoleUPDATE: Update user role
- RoleDELETE: Delete a user role
