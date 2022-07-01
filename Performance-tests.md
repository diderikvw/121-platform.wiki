# Load testing the platform
## Generating test data
The following library can generate a CSV-file with large amounts of data:
https://github.com/TheBlackHacker/csv-test-data-generator
 
Download generator.js(+related code) from the link above.
One of the following commands can be used to generate a test data set:
 
NLRC (LVV)

`node generator.js "id,note,phoneNumber,preferredLanguage,fspName,paymentAmountMultiplier,namePartnerOrganization,nameFirst,nameLast,vnumber,whatsappPhoneNumber" "seq,alpha(0),digit(11),pick(en|nl),pick(Intersolve-whatsapp|Intersolve-no-whatsapp),pick(1|2),alpha(10),first,last,digit(10),digit(11)" 5000 pa5000registered.csv`
