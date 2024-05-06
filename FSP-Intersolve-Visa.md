# Mapping of the card statuses
One of the ways people can receive cash support via the 121 Platform is via Visa Debit Cards. To make this work the 121 Platform is integrated with a Visa-related API provided by Intersolve. For a general idea of how this integration works, see the Intersolve Visa-related UML Activity Diagrams on the [[Use Cases]] page.

To keep the 121 Portal simple and intuitive for Portal Users the system automatically maps various technical statuses relating to Intersolve Visa Cards to a single "121" Visa Card Status, along with an Explanation text if relevant. Also, this 121 Visa Card Status determines which card-related actions are available to Portal Users. 

The system determines the "121" Visa Card Status by loading a "definition" CSV file in the code. To see which combination of Intersolve Wallet Status, Intersolve Wallet Blocked, Visa Card Status and if a Wallet is the active Wallet for a person results in which "121" Visa Card Status and possible actions, see the CSV file located here:

services/121-service/src/payments/fsp-integration/intersolve-visa/services/visaStatusMap.csv

# Configure Cover Letter Code 
We can configure and send cover letter code from our 121 application to Intersolve visa during the debit card generation. To configure the cover letter code we are currently using FSP configuration to store the code into our 121 application for program specific integration and then during the card generation we read that cover letter code configuration according to program and send it to Intersolve.

### How to configure cover letter code by program
To configure cover letter code use the API call `POST /api/programs/{programId}/fsp-configuration` with following payload as body to configure it for specific program:

```
{
  "fspId": 3,
  "name": "coverLetterCode",
  "value": "RC01"
}
```

*** if there is no cover letter code for Intersolve integration then the payout is going to fail for PAs and it will display error with message `No coverLetterCode found for financial service provider under program ${programId}. Please update the program's financial service provider cofinguration.`

# Configure Brand Code
To configure Brand code, use the API call `POST /api/programs/{programId}/fsp-configuration` with the following payload as body to configure it for specific program:

 ```
{
  "fspId": 4,
  "name": "brandCode",
  "value": "K259_001"
}
```