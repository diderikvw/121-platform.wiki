The following diagram shows the Statuses that a Person Affected can have during a Program in the 121 platform.

[[/images/personaffectedstatus.drawio.png|Statuses of a Person Affected in the 121 Platform]]

## Description of each Status

- Created: a Person Affected created an account in the PA App
- Imported: a Person Affected was imported via the 121 Portal
- Invited: a Person Affected received an invite notification to register for a Program
- Registered: a Person Affected completed the registration in the PA App
- Selected for Validation: a Person Affected was selected for validation via the 121 Portal
- Validated: a Person Affected was validated in the AW App
- Included: a Person Affected was included for receiving payments via the 121 Portal
- Rejected: a Person Affected was found to be incorrectly registered via the 121 Portal and should not be considered for inclusion
- Inclusion ended: a Person Affected who was issued one payment or more and who will not receive anymore payments
- Paused: A Person Affected who is temporarily not included because an action needs to be completed. For example, a phone number needs to be updated.
- No longer eligible: a Person Affected who would be included and receive payments, but who did not register in time and is now no longer eligible to receive payments
- Deleted: a Person Affected whose personally identifiable and privacy-sensitive information has been removed; things like status change timestamps and payment history are preserved for metrics and included in some exports; note that it is possible to delete a Person Affected from every status, except status Included
- Completed: a Person Affected that has received their maximum amount of payments. PAs with this status should not be able to receive any new payments.