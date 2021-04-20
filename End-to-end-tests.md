This page contains a list of End-to-end tests that can be performed on the 121 Platform. We describe each test based on a scenario using the Given-When-Then pattern and we categorize these scenarios by feature and then by User Interface: Person Affected (PA) App, Aid Worker (AW) App and Humanitarian Organization (HO) Portal.

## What are End-to-end tests?
>"End-to-end testing is a technique that tests the entire software product from beginning to end to ensure the application flow behaves as expected. It defines the product’s system dependencies and ensures all integrated pieces work together as expected.

>The main purpose of End-to-end (E2E) testing is to test from the end user’s experience by simulating the real user scenario and validating the system under test and its components for integration and data integrity."

https://www.katalon.com/resources-center/blog/end-to-end-e2e-testing/

## How to describe End-to-end tests?
We can conceptually describe End-to-end tests using the Given-when-then pattern:

https://martinfowler.com/bliki/GivenWhenThen.html


## Person Affected App

### Feature: Registering for a Program

TODO: Add/edit scenario(s) for program with validation


```
  Scenario: Person affected registers for Program with new account
    Given the Program is in the Registration, Inclusion, Review Inclusion or Payment phase
      And I have not yet registered for this Program

     When I register for the Program

     Then I should see a Thank you message
      And I should receive an SMS message
      And my information should show up in the HO Portal
```

```
  Scenario: Person affected tries to registers again with new account
    Given the Program is in the Registration, Inclusion, Review Inclusion or Payment phase
      And I have already registered for this Program

     When I register for the Program by creating a new account
      And I enter the same full name as I did the first time

     Then I should see a message that my name is not unique
      And I cannot continue registration
```

```
  Scenario: Person affected tries to registers again with existing account
    Given the Program is in the Registration, Inclusion, Review Inclusion or Payment phase
      And I have already registered for this Program

     When I register for the Program by creating my existing account

     Then I should see the complete conversation history
      And I cannot register again
```

### Feature: Delete Account
TODO

## Aid Worker App
TODO

### Feature: Do validation
TODO: add scenario for validation



## Humanitarian Organization Portal

### Feature: Open Program for Registration and Validation
TODO

### Feature: Move Program to Review Inclusion
TODO

### Feature: Export Inclusion ist
TODO

