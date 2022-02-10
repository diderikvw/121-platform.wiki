This page contains an overview of the Roles and their related Permissions. A User can have multiple Roles. See [[Actors]] for the types of Users.

The following roles will be created by default:

- View: meant for Portal Users who are allowed to view only and cannot perform any actions.
- Field Validation: allows Users to use the Aid Worker App.
- Run Program: meant for Portal Users who should be able to 'run a program', meaning to do actions necessary, but not necessarily see PII.
- Handle Personally Identifiable Information (PII): meant for Portal Users who should be able to see all information of People Affected.
- Administrator: meant for "technical IT people" who can do everything, including calling functions via the API for which no UI currently exists.

## Available features in 121-system

- Below is a list of features in 121, divided by interface, and to which roles they are accessible.
- Underneath that is a list of all permissions in 121, and which roles have these permissions.
- TO DO: make a mapping from features to permissions.

### Features in the 121 Portal

| Features                               | View | Field Validation | Run Program | Handle PII | Administrator |
| -------------------------------------- | ---- | ---------------- | ----------- | ---------- | ------------- |
| See all data in Portal except PII      | v    |                  | v           | v          | v             |
| See PII                                | v    |                  |             | v          | v             |
| Open detailed info per PA popup        |      |                  |             | v          | v             |
| Change PA details from popup           |      |                  |             | v          | v             |
| Change own password                    | v    |                  | v           | v          | v             |
| Manage Aid Worker accounts             |      |                  | v           |            | v             |
| Open for Registration                  |      |                  | v           |            | v             |
| Import People Affected                 |      |                  | v           | v          | v             |
| Import Registrations                   |      |                  | v           | v          | v             |
| Export People Affected                 |      |                  |             | v          | v             |
| Export list: Selected for validation   |      |                  |             | v          | v             |
| Select for Validation                  |      |                  | v           |            | v             |
| Move to Inclusion                      |      |                  | v           |            | v             |
| Include                                |      |                  | v           | v          | v             |
| Reject                                 |      |                  | v           | v          | v             |
| Move to Review Inclusion               |      |                  | v           | v          | v             |
| Export list of duplicate phone numbers |      |                  | v           |            | v             |
| Export Inclusion list                  |      |                  |             | v          | v             |
| Move to Payment                        |      |                  |             | v          | v             |
| Export list of payment data            |      |                  |             | v          | v             |
| Export list of unused vouchers         |      |                  |             | v          | v             |
| Do (single) payment                    |      |                  | v           |            | v             |
| Retry (all) failed payments            |      |                  | v           |            | v             |
| Retry single payment                   |      |                  | v           | v          | v             |
| Send SMS/WhatsApp text-message         |      |                  | v           | v          | v             |
| Export payment FSP-instructions        |      |                  |             | v          | v             |
| Move to Evaluation                     |      |                  | v           |            | v             |

### Features in the Aid Worker App

| Features | View | Field Validation | Run Program | Handle PII | Administrator |

# Permissions in the 121 Portal

NOTE: Administrator has all permissions mentioned.

## Pages

#### Dashboard

#### Aidworkers

#### Design

#### Registration & Validation

#### Inclusion

#### Review Inclusion

#### Payment

#### Evaluation

| Permission                             | View | Field Validation | Run Program | Handle PII | Administrator |
| -------------------------------------- | ---- | ---------------- | ----------- | ---------- | ------------- |
| See all data in Portal except PII      | v    |                  | v           | v          | v             |
| See PII                                | v    |                  |             | v          | v             |
| Open detailed info per PA popup        | v    |                  |             | v          | v             |
| Change PA details from popup           |      | v                |             | v          | v             |
| Change own password                    | v    | v                | v           | v          | v             |
| Manage Aid Worker accounts             |      |                  | v           |            | v             |
| Open for Registration                  |      |                  | v           |            | v             |
| Import People Affected                 |      |                  | v           | v          | v             |
| Import Registrations                   |      |                  | v           | v          | v             |
| Export People Affected                 |      |                  |             | v          | v             |
| Move to Next phase                     |      |                  |             | v          | v             |
| Export list: Selected for validation   |      |                  |             | v          | v             |
| Select for Validation                  |      |                  | v           |            | v             |
| Include                                |      |                  | v           | v          | v             |
| Reject                                 |      |                  | v           | v          | v             |
| Export list of duplicate phone numbers |      |                  |             | v          | v             |
| Export Inclusion list                  |      |                  |             | v          | v             |
| Export list of payment data            |      |                  |             | v          | v             |
| Export list of unused vouchers         |      |                  |             | v          | v             |
| Start payout now                       |      |                  | v           | v          | v             |
| Retry all failed payments              |      |                  | v           | v          | v             |
| Retry single payment                   |      |                  | v           | v          | v             |
| Send SMS                               |      |                  | v           | v          | v             |
| Export payment instructions            |      |                  |             | v          | v             |

## Permissions in the Aid Worker App

| Permission                           | View | Field Validation | Run Program | Handle PII | Administrator |
| ------------------------------------ | ---- | ---------------- | ----------- | ---------- | ------------- |
| Change password                      |      | v                |             |            | v             |
| Download validation data             |      | v                |             |            | v             |
| Do validation                        |      | v                |             |            | v             |
| Upload validation data               |      | v                |             |            | v             |
| Search registration by name or phone |      | v                |             | v          | v             |

### Features for functions called via API

| Features                             | View | Field Validation | Run Program | Handle PII | Administrator |
| ------------------------------------ | ---- | ---------------- | ----------- | ---------- | ------------- |
| Create User                          |      |                  |             |            | v             |
| Export monitoring data               |      |                  |             |            | v             |
| Search registration by name or phone |      |                  |             |            | v             |
| Update program (questions) data      |      |                  | v           |            | v             |
| Update custom attributes data        |      |                  | v           |            | v             |
| Update instance data                 |      |                  | v           |            | v             |
| Update FSP (questions) data          |      |                  |             | v          | v             |

---

## Available permissions in 121-system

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
| RoleCREATE                                    |      |                  |             |            | v             |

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

- RoleCREATE: Create new user role
