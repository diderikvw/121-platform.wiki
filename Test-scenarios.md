This page contains (a start of) scenarios to test for.

## Payout

### One or multiple registrations with the same payment-address(phone-number)

#### 1. There is maximum one registration per payment-address.
  - Payment succeeds for all People Affected
  - Person Affected receives initial WhatsApp message about receiving one voucher (+ any older uncollected vouchers)
  - If replied "_yes_", the Person Affected receives:
    * a WhatsApp message about receiving one voucher (incl. the voucher image)
    * ... + any older uncollected vouchers (without text)
    * ... + one explanation image

#### 2. There is 1 rejected and 1 included registration on one payment-address. 
  - Works exactly as (1)

#### 3. There are 2 or more _included_ registrations on one payment-address.
  - Payment succeeds 
  - Person Affected receives initial WhatsApp message about receiving multiple vouchers for this week + also any older uncollected vouchers
  - If replied 'yes', Person Affected receives:
    * a WhatsApp message about receiving multiple vouchers (incl. the first voucher image)
    * ... + any additional vouchers for this week (without text)
    * ... + any older uncollected vouchers (without text)
    * ... + one explanation image

#### 4. There are 2 (or more) included registrations on one payment address at moment of payout. But before "_yes_" reply, 1 (or more) are rejected.
  - Works exactly as (3)
  - The status at moment of payout is relevant, not the status at the moment of the "_yes_" reply.
  - This specifically enables to immediately end inclusion for People Affected after their last payout, without having to wait for their reply.

## End-to-end tests

```
Feature: Registering for a Program in PA App
  Scenario: Person affected registers for Program with new account
    Given the Program is in the Registration, Inclusion, Review Inclusion or Payment phase
      And I have not yet registered for this Program

     When I register for the Program

     Then I should see a Thank you message
      And I should receive an SMS message
      And my information should show up in the HO Portal
```

```
Feature: Registering for a Program in PA App
  Scenario: Person affected tries to registers again with new account
    Given the Program is in the Registration, Inclusion, Review Inclusion or Payment phase
      And I have already registered for this Program

     When I register for the Program by creating a new account
      And I enter the same full name as I did the first time

     Then I should see a message that my name is not unique
      And I cannot continue registration
```

```
Feature: Registering for a Program in PA App
  Scenario: Person affected tries to registers again with existing account
    Given the Program is in the Registration, Inclusion, Review Inclusion or Payment phase
      And I have already registered for this Program

     When I register for the Program by creating my existing account

     Then I should see the complete conversation history
      And I cannot register again
```



