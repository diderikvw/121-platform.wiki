This page contains an overview of the Roles and their related Permissions. A User can have multiple Roles. See [[Actors]] for the types of Users.

A User can have the following Roles:

- View: meant for Portal Users who are allowed to view only and cannot perform any actions.
- Field Validation: allows Users to use the Aid Worker App.
- Run Program: meant for Portal Users who should be able to 'run a program', meaning to do actions necessary, but not necessarily see PII.
- Handle Personally Identifiable Information (PII): meant for Portal Users who should be able to see all information of People Affected.
- Administrator: meant for "technical IT people" who can do everything, including calling functions via the API for which no UI currently exists.

## Permissions in the 121 Portal

| Permission                             | View            | Field Validation | Run Program  | Handle PII | Administrator 
| ---------------------------------      |-----------------| ---------------- | -----------  | ---------- | -------------
| See all data in Portal except PII      |       v         |                  |       v      |     v      |       v
| See PII                                |       v         |                  |              |     v      |       v
| Open detailed info per PA popup        |                 |                  |              |     v      |       v
| Change PA details from popup           |                 |                  |              |     v      |       v
| Change own password                    |       v         |                  |       v      |     v      |       v
| Manage Aid Worker accounts             |                 |                  |       v      |            |       v
| Open for Registration                  |                 |                  |       v      |            |       v
| Import People Affected                 |                 |                  |       v      |     v      |       v
| Import Registrations                   |                 |                  |       v      |     v      |       v
| Export People Affected                 |                 |                  |              |     v      |       v
| Export list: Selected for validation   |                 |                  |              |     v      |       v
| Select for Validation                  |                 |                  |       v      |            |       v
| Move to Inclusion                      |                 |                  |       v      |            |       v
| Include                                |                 |                  |       v      |     v      |       v
| Reject                                 |                 |                  |       v      |     v      |       v
| Move to Review Inclusion               |                 |                  |       v      |     v      |       v
| Export list of duplicate phone numbers |                 |                  |       v      |            |       v
| Export Inclusion list                  |                 |                  |              |     v      |       v
| Move to Payment                        |                 |                  |              |     v      |       v
| Export list of payment data            |                 |                  |              |     v      |       v
| Export list of unused vouchers         |                 |                  |              |     v      |       v
| Do (single) payment                    |                 |                  |       v      |            |       v
| Retry (all) failed payments            |                 |                  |       v      |            |       v
| Retry single payment                   |                 |                  |       v      |     v      |       v
| Send SMS/WhatsApp text-message         |                 |                  |       v      |     v      |       v
| Export payment FSP-instructions        |                 |                  |              |     v      |       v
| Move to Evaluation                     |                 |                  |       v      |            |       v


## Permissions in the Aid Worker App

| Permission                 | View            | Field Validation | Run Program  | Handle PII | Administrator 
| -------------------------- |-----------------| ---------------- | -----------  | ---------- | -------------
| Change password            |                 |        v         |              |            |       v
| Download validation data   |                 |        v         |              |            |       v
| Do validation              |                 |        v         |              |            |       v
| Upload validation data     |                 |        v         |              |            |       v


## Permissions for functions called via API

| Permission                           | View            | Field Validation | Run Program  | Handle PII | Administrator 
| -------------------------------------|-----------------| ---------------- | -----------  | ---------- | -------------
| Create User                          |                 |                  |              |            |       v
| Export monitoring data               |                 |                  |              |            |       v
| Search registration by name or phone |                 |                  |              |            |       v
| Update program (questions) data      |                 |                  |              |            |       v
| Update program custom attributes     |                 |                  |              |            |       v
| Update instance data                 |                 |                  |              |            |       v
| Update FSP (questions) data          |                 |                  |              |            |       v


