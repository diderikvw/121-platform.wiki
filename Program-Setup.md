## Instances
- Is an instance set up per client?
  - At the moment, there is an instance set up per client, but in the future the idea is to have all clients on one general instance

## Set up of program
- How do I create a new program?
  - Prepare Kobo form so that it is correctly set up
    - Make sure all fields that are going to be part of the program have a `label` (thus calculated fields as well! - incl. scope)
    - Make sure all mandatory questions are in the form, either calculated based on questions or 'static' / default for all registrations. The mandatory fields are: `fspName`, `maxPayments` and `preferredLanguage`. Also make sure the answers to these questions coincide with the options of these fields in 121.
    - Add "Program configuration" questions, like the attributes in the Overview page, and other meta data
      - Review the following template to see which program configurations are necessary: [Template XLS Form](https://rodekruis.sharepoint.com/sites/FCBAVK-510/Gedeelde%20%20documenten/Cash%20IM/Template%20Create%20Program.xlsx?d=w23114ce186614da59c828753bbf94f7a&csf=1&web=1&e=I1e4my) (Last 21 rows in template)
      - There are fields that can contain comma separated values, namely: `fullnameNamingConvention`, `language`, `financialServiceProviders` - _This is not working correctly yet, to review!_
    - Add tags for questions
      1. that are FSP questions, so that these questions are not created again
      2. that the program team would like to deduplicate on
      - How:
        - If you work with XLS Form you should add a new column called `hxl` and in the rows of the specific questions put the following: `#121+dedupe` (for deduplication) or `#121+fsp` (for FSP question)
        - If you work with Kobo Builder you should go to the question, click on the `Settings` button and add the HXL tags as follows: ![image](https://github.com/global-121/121-platform/assets/26870656/503393a0-fde7-4653-842b-2023b58d816a)
      - NB: One field can only contain one of the two tags. If a field is a FSP question AND it should be a field used for deduplication, this can be done currently by updating the FSP question via the API endpoints, which means it's done on an instance level.
    - FSP questions should have the exact same internal name as in 121, OR the Kobo Connect headers should be changed later to the correct internal name used in 121
      - Each FSP has a standard set of questions (eg. for Visa we need street, postal code, etc. - for AH voucher we need phone number)
      - The FSP questions (and its internal names) related to a certain FSP can be obtained by using `GET /api/financial-service-providers`
    - Phone number should be called `phoneNumber`
    - Phone number should be including country code
    - Dropdown type of questions cannot be empty in 121, so make sure that something is being send, also if by skip logic this question would be empty (and make sure that the default answer option is also in 121, eg. "No response")
    - Tip: Review if the answers of dropdown fields could expand in the future (eg. for location), and define if it should be better to have this field as text in 121 (should be manually configured later) - Problem is that if in 121 a field is dropdown and the answer received is something that is not an option for that field, 121 does not accept it and the sending of the registration from Kobo to 121 fails (eg. the initial form has two options on location: Den Haag and Amsterdam, thus in 121 these two options are created for the location field. During registration, the team adds a new location: Utrecht - this option is not automatically added to 121 and thus the sending of these registrations from Kobo to 121 will fail! If the field is text in stead of dropdown, this is no issue)
  - Go to "Create program" in the menu
  - Set the Kobo Token and Kobo Asset ID
    - Kobo Token: Go to [kobo.ifrc.org/token](https://kobo.ifrc.org/token/) while being logged in as a user with access to the Kobo form (assuming the Kobo form is on the IFRC server)
    - Kobo Asset ID: Can be found in the URL of the Kobo form in the 'back-end' (kobo.ifrc.org/#/forms/**[assetID]**/summary)
  - If not there already, create a Kobo user for the instance
    - Use `POST /api/financial-service-providers`
  - Add the Kobo user to the program team of the program that you just created. The role should be to only create registrations.
    - Go to the program that you just created through the Home page. Then click on `Team` in the program menu.
    - eg.
![image](https://github.com/global-121/121-platform/assets/1260402/1bb45126-b71e-45fc-ad8b-cfb709a46c47)

  - Add the following headers to the REST Service in KOBO - https://kobo.ifrc.org/#/forms/**[assetID]**/settings/rest
    - `url121` - eg. `https://training.121.global`
    - `username121` - the email address of the kobo user added above, eg. `kobo-user@training.121.global`
    - `password121`
    - and if necessary `programid`
  - Test if it works :)
- Creation of program fails, what can I check?
  - No option of a dropdown question is set to NaN
    - Could happen when using xlsTo121 (option None -> NaN) - _Interesting to check how this works with the "Create program" functionality_
  - Admin role should be set up in the instance, although the admin user does not even has to have this role assigned
- Kobo Connect does not work, what can I check?
  - select_one / dropdown questions in 121 cannot be empty, make sure they are posted (if necessary with a default answer, eg. No response)
  - phoneNumber should always be part of the payload
    - Although can be empty if allowEmptyPhoneNumber is set to true in the program set up
- What are the distribution frequencies I can use?
  - _Add answer_
- Program Questions
  - answerType must be one of the following values: numeric, dropdown, tel, text, date
  - questionType must be one of the following values: standard, custom
