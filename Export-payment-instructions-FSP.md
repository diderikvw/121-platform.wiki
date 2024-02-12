This manual generic FSP can be used when no API-FSP integration is available for a program. 
- When initiating a payment with a non-api FSP no payment instructions will be sent directly to the FSP yet. 
- Instead, the portal-user must export the payment instructions by selecting the right payment from the dropdown list in the payment page and pressing 'Export FSP instructions'.
- This particular manual generic FSP is called 'Excel' (use this name e.g. in imports) and shows as 'Export Payment Instructins' in the portal.
- You can configure which columns are included in the export in 2 ways:
    - at program setup, by specifying `columnsToExport` in the initial program-json, see example below:

`"financialServiceProviders": [`
    `{`
      `"fsp": "Excel",`
      `"configuration": [`
        `{`
          `"name": "columnsToExport",`
          `"value": "[\"name\", \"birthdate\", \"documentid\"]"`
        `}`
      `]`
    `}`
  `]`

    - later by creating or updating a program-fsp-configuration using either `POST /api/programs/{programId}/fsp-configuration` or `PUT /api/programs/{programId}/fsp-configuration/{programFspConfigurationId}`.
- `columnsToExport` must be an array of strings, where the array-elements can be any program-questions, program-custom-attributes or root-level registration attributes (e.g. `paymentAmountMultiplier`). 
- There is only validation on whether the supplied `value` is a string or an array of strings, but not specifically if in the case of `name=columnsToExport` it is an array of strings, which it should be. 
- There is also no validation on whether the array-elements are known attributes. If it contains unrecognized elements, these will simply be ignored in the export.
- Lastly, if no `columnsToExport` is specified, then all program-questions and program-custom-attributes will be exported, but no root-level registration attributes.
