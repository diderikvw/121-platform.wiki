This page contains a functional description of how to configure an Instance of the 121 Platform and create a Program.

An Instance refers to an "installation" of the 121 Platform software on a (virtual) Server. The idea is that an organization runs one Instance of the 121 Platform and can use that for all their Programs. However, at the moment the 121 Platform only supports running one Program per Instance.

With installing an Instance comes the configuration of that Instance. And with creating a Program comes the configuration of that Program. Configuration of an Instance and creation of a Program are currently handled together by loading a so-called "seed script". A seed script is a text-based document that the 121 Platform reads to configure an Instance and create a Program. At the moment it is not possible for a Portal User to configure an Instance or create a Program. This has to be done by an Administrator (technical person) via an API Call.

This page contains functional descriptions of the configuration options of an Instance and the options when creating a Program. A User may create a document in plain language describing the desired options. An administrator then needs to manually transform this document into a seed script.

## Configuration of an Instance
1. Available languages?
2. Logo/favicon?
3. Running mode prod/dev?
4. ?

## Creating a Program
1. Location: the geographical location of the Program. Is only shown in the Dashboard and has no effect on any functionality.
2. Title: the title of the Program, as shown for selection to a Person Affected during Registration in the PA App and in the Portal.
3. NGO: The name of the NGO running the Program. Is only shown in the Dashboard and has no effect on any functionality.
4. Start date: start date of the program. Effect on functionality?
5. End date: end date of the program. Effect on functionality?
6. Currency: the currency in which the People Affected are paid out. Is only shown in the Dashboard and has no effect on any functionality.
7. Distribution frequency: the interval with which payments will be done in the Program. Is only shown in the Dashboard and has no effect on any functionality.
8. Distribution duration: the number of Payments that will be done during the Program.
9. Transfer value: the default transfer value per PA for each Payment. Can be changed manually before each Payment.
10. Inclusion calculation type: not implemented, has no effect on functionality.
11. Minimum score needed: not implemented, has no effect on functionality.
12. Top X highest scores included: not implemented, has no effect on functionality.
13. Meeting documents: a list of documents that a Person Affected should bring to their validation appointment. The PA App shows this list of documents text at the end of the Registration.
14. Notification messages: a collection of notification messages that the Platform automatically sends via SMS or Whatsapp, for example after a Person Affected finished Registration or when a digital voucher is available.
15. Notification-number example value: an example of the phone number format a Person Affected needs to input during registration, for receiving notifications via SMS. The example should include the country code.
16. Description: general: ?
17. Description: location: ?
18. Description: Humanitarian objective: ?
19. Description: Cash Type: the type of cash transfer for this Program. The value has no effect on functionality.
20. Program includes validation: can have value true or false, configuring if the Validation functionality is enabled for this Program. If enabled, then the tab in the Portal "Registration" becomes "Registration and Validation", People Affected can get the statuses Selected for Validation and Validated, a Person Affected can scan a QR code during Registration or can have a QR code generated on their device for linking the Registration data to the Validation process, Portal Users can download a Validation list, Aid Worker accounts can be created/managed and the Aid Worker App (AW App) is available for validating the data of People Affected.
21. Inclusion criteria: a collection of questions that a Person Affected needs to answer during Registration in the PA App. Some people refer to Inclusion criteria as a Vulnerability Assessment or Program Questions. A Program can have any number of criteria. See below for the types and parameters that a criterium can have.
22. Financial Service Providers: a collection of the Financial Service Providers that are available for this Program, including any configuration parameters the FSP needs. 

### Inclusion Criterium
An Inclusion Criterium (also called Program Question or Vulnerability Assessment Question) can have the following parameters:
- Name: the named ID the Platform internally uses to refer to this criterium
- Label: the question as the Person Affected sees it during Registration. This is a collection of labels, one per language.
- Answer Type: how a Person Affected can answer this criterium, being: as text, radio buttons or a phone number.
- Placeholder: the format in which the Person Affected needs to answer the question, the Person Affected sees the Placeholder before answering.
- Options: a collection of answering options, if the Answer Type is radio buttons.
- Scoring: a collection of numerical scores attached to each of the answering options, intended for calculating an Inclusion Score (also called a Vulnerability Score)
- Persistence: yes or no, indicated if the answer will be saved after validation. To protect privacy the Platform deletes all non-persistent answers after Validation is completed and final Inclusion Score calculated.
- Export: a collection of export types for which this answer will be exported. This only works if the answer is Persistent.

