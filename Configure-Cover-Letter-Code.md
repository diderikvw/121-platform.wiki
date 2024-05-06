# Configure Cover Letter Code for Intersolve Visa 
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
