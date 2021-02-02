This page contains the main requirements that were used to design and develop the 121 platform.

## Architectural Requirements

*1. Organizations must be able to run their own instance of the system*

The system must allow any organization to install the software on their own server and database, resulting in their own instance.


*2. Users of this instance must not see the data of any other instance in any user interface.*


*3. Organizations must be able to setup their instance with configuration of the system only, without the need for changing any code.*


*4. System components must use standard REST APIs to expose functionality to other components/systems*


*5. System must be designed to work with low bandwidth*


*6. System must be able to provide data integrity in areas with intermittent or unpredictable internet connectivity*


## Performance Requirements

*1. System must be able to handle at least 1000 simultaneous persons affected in a single program*
 
## Functional

*1. System must support multiple programs*

An instance of the system must allow running multiple programs at the same time. 
NOTE: At this moment the 121 platform does not support this requirement. An instance can only have 1 program.


*2. Person affected must be able to register for identity and program using their own device.*


*3. Person affected must be able to register for identity and program using someone else's device.*


*4. Person affected must be able to register for identity and program using a device of the Humanitarian Organization.*


*5. Illiterate Person affected must be able to register for identity and program with human assistance (Proxy).*

An illiterate person cannot read full texts and cannot remember and/or enter a username and password and does not know how to spell their own name.
 
Illiterate people often have their phone number written on a piece of paper with them or they know how to show it to someone on their phone.


*6. Person affected must be able to listen to text in the User Interface as audio*

In the Person affected app all relevant UI elements and texts should be available in audio, so a user who cannot read can still use the app.


*7. Person affected must be able to register for identity and program also when validation of Persons affected has started.*


*8. Person Affected App must be made suitable for feature phones*

NOTE: at this moment the 121 platform does not support this requirement. The Person Affected App only works on devices with a modern and recent web browser like FireFox, Edge and Chrome.


*9. Person Affected App works with a screen resolution width of 360 pixels or more*

 
*10. Person Affected must be able to use the system without being continuously online*

NOTE: at this moment the Person Affected app will work with poor network quality (intermittent connectivity), but does need internet connection at times during the registration process. Low/no connectivity support can be improved.


*11. Aid worker web app must work on Android version 4.2.2+ with web browser Chrome 80+**


*12. Program can be done with and without validation of Persons affected*

The validation functionality is optional/configurable: it has to be possible to do a program with validation functionality enabled or disabled. When disabled, the users and especially Persons affected should not receive any information or communication regarding the validation process.


*13. Validation in the Aid worker web app must function without internet connection*

*14. Person affected web app and Aid worker web app must perform input validation*

The platform supports the following input validations for the Person affected app and Aid worker app:
- Required (not empty)
- Numbers only
- Confirmed password is identical to entered password
- Date field, only valid dates can be entered according to input mask
- Phone number is exactly 10 numbers including country code, only valid numbers can be entered according to input mask and are checked with the Twilio service when there is an internet connection
- E-mail address, validates according to emailregex.com
Functional
Person affected web app must work on Android version 4.2.2+ with web browser Chrome 80+
Web-based QR code scanning we tested on Android version 4.2.2 and Chrome version 80 and various newer version and those works.
Nonfunctional
Code and documentation must be available with open source license during or after the project ends
 
Regulatory
System must be GDPR compliant
System must a.o. be accompanied by a Data Processing Agreement
Regulatory
System should be able to provide insight in the use of algorithms for decision making
 
Security
PA application must never store private keys outside of PA direct control
 
Security
PA must be able to securely access credentials wallet whether it is stored on their device, on a server or a cloud agent
 
Security
System must provide a person affected an easy way to backup and restore the wallet
 
Security
System must ensure that PII of all individual participants, PAs and AW is secure from end-to-end
 
Security
System must provide an easy way to backup and restore the software components and data of the system
 
Security
System must pass a security audit
 
Security
System must use pairwise encryption for secure communications
 
Security
System must use TLS encryption for secure communications
 
