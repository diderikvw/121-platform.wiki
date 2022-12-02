The 121 Platform has a simple yet powerful integration with [Twilio Flex](https://www.twilio.com/flex), the Contact Center Software from Twilio. This integration allows a user (Contact Center Agent) too see data of a person known in the 121 Platform from their Twilio Flex user interface. 

The 121 Platform provides a URL that can be included inside Twilio Flex in the so-called CRM panel as an HTML iframe. This URL takes a phone number as query parameter to look up the data in the 121 Platform. Depending on the Twilio Flex implementation, it could work as when a call or message comes in from a person, a so-called Task is opened and the phone number of that person is passed into the URL of the 121 Platform.

This is the URL to use:

https://(baseURL)/portal/iframe/recipient?phonenumber=(phonenumber) 

For example:
https://121.redcross.nl/portal/iframe/recipient?phonenumber=31600000000




On this page the helpdesk agent can login using his/her 121-credentials and can then view the PA information that is known in the 121-platform in an Iframe.