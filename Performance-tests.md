# Load testing the platform
## Generating test data
The following library can generate a CSV-file with large amounts of data:
https://github.com/TheBlackHacker/csv-test-data-generator
 
Download generator.js(+related code) from the link above.
One of the following commands can be used to generate a test data set:
 
### NLRC

```
node generator.js \ 
    "id,note,phoneNumber,preferredLanguage,fspName,paymentAmountMultiplier,namePartnerOrganization,nameFirst,nameLast,vnumber,whatsappPhoneNumber" \
    "seq,alpha(0),digit(11),pick(en|nl),pick(Intersolve-whatsapp|Intersolve-no-whatsapp),pick(1|2),alpha(10),first,last,digit(10),digit(11)"  \
    5000 121-registered-pa_5000.csv
```

### Speeding up importing test-data
You can greatly reduce the time it takes to import by skipping some (non-essential) steps, like the following:

```ts
const phoneNumberResult = await this.lookupService.lookupAndCorrect(...
```

with:

```ts
const phoneNumberResult = record.phoneNumber;
```

### Blowing up data in database directly.
Instead of importing registrations through (interface or API) of 121-platform, you can also create 1 PA and then 'blow it up' to many PAs directly in the database. Similarly for payment data. See an example script for doing this for an NLRC-program to get 1,024 PAs with each 64 payments [here](https://github.com/global-121/121-platform/blob/master/features/test-registration-data/get-transaction-bulk-test.sql). Note that this does not correctly fill all related data like the 'registration_data' and 'registration_data_change' tables. This matters depending on the use case. But for measuring for example relative before vs after differences in loading the PA-table this is often good enough. 

## Performing the tests
You should use a **_production_** build to test the performance.
When testing, throttle the internet connection to 'Fast 3G'. This way we can simulate a slow(er) connection.

**IMPORTANT**: Watch out with testing bulk messages, we don't want to spend our Twilio funds.
And we want to test _our own code_ and not someone else's code, so make sure to set the `MOCK_TWILIO` and `MOCK_INTERSOLVE` ENV-variables. 

When performing the tests, the core features should at least be tested:
- Registering a PA
- Bulk actions (including etc.)
- Using the PA table (filtering etc.)
- Doing a payment
- Exporting

## Measurements
- Screens shouldn't take longer than 2 seconds to load
- No API calls are timing out