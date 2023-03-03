The 121 Platform provides an endpoint that can be used with [webhooks](https://docs.espocrm.com/administration/webhooks/#webhooks) from EspoCRM. This endpoint takes an array of objects. Currently this only works for updating entities in EspoCRM.

A couple of things need to be done for this integration to work:
- [Set up a webhook](https://docs.espocrm.com/administration/webhooks/#subscription) in EspoCRM for the entity you want to receive updates about.
The target URL for the webhook is: `https://{baseURL}/api/espocrm/update-registration`. For local development you can use use e.g. `ngrok` for this. 
- With the webhook successfully registered you should have a secret and webhookId now. This is needed to register the webhook in the 121 Platform. The URL to POST the details: `https://{baseURL}/api/espocrm/webhooks`. <br/> The POST request should have a body containing:<br/>
`{
  "referenceId": "<webhookId>",
  "actionType": "update",
  "entityType": "registration",
  "secretKey": "<secret>"
}`

Note: it's important that the name of the field in the entity in EspoCRM corresponds with the name of the program questions, fsp questions, custom attribute. Otherwise the fields will not get updated in the 121 Platform.


