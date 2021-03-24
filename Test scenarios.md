This page contains (a start of) scenarios to test for.

## Payout

### Scenarios related to having either one or multiple registrations with the same payment address (phone-number)

1. There is maximum one registration per payment address (phone-number).
  - Payment succeeds for all People Affected
  - Person Affected receives initial WhatsApp message about receiving one voucher + potentially any older uncollected vouchers
  - If replied 'yes', Person Affected receives WhatsApp message about receiving one voucher (incl. the voucher image) + any older uncollected vouchers (without text) + one explanation image

2. There is 1 rejected and 1 included registration on one payment address (phone-number). 
  - Works exactly as (1)

3. There are 2 or more included registrations on one payment address (phone-number).
  - Payment succeeds 
  - Person Affected receives initial WhatsApp message about receiving multiple vouchers for this week + also any older uncollected vouchers
  - If replied 'yes', Person Affected receives WhatsApp message about receiving multiple vouchers (incl. the first voucher image) + any additional vouchers for this week (wihout text) + any older uncollected vouchers (without text) + one explanation image

4. There are 2 (or more) included registrations on one payment address at moment of payout. But before 'yes' reply, 1 (or more) are rejected.
  - Works exactly as (3)
  - The status at moment of payout is relevant, not the status at the moment of the 'yes' reply.
  - This specifically enables to immediately end inclusion for People Affected after their last payout, without having to wait for the 'yes' reply.