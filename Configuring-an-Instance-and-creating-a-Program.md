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
14. Notification messages: 

