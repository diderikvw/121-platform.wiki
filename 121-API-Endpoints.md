### Using 121 API Endpoints

- **Authentication:**
  - Log in as an admin before using API endpoints. This can be done via the `POST/api/users/login` endpoint with credentials from Bitwarden.

- **Execution Process:**
1. Click on the desired API endpoint.
2. Select `Try it out`
3. Input required data fields as indicated, you may use the default input in the request body as an example.
4. Click `Execute` and review the response:
    - **Response Codes:** 
    - [Informational responses](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status#information_responses) (100 – 199)
    - [Successful responses](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status#successful_responses) (200 – 299)
    - [Redirection messages](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status#redirection_messages) (300 – 399)
    - [Client error responses](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status#client_error_responses) (400 – 499)
    - [Server error responses](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status#server_error_responses) (500 – 599)
    - Information from [first Google hit](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)
    - **Response Body:** Contains detailed information depending on the endpoint used.

### HTTP Request Methods Used by 121 API Endpoints

- `GET` Retrieve data from a specified resource.
- `POST` Submit an entity to a specified resource, potentially altering the server's state.
- `PATCH` Apply partial modifications to a resource.
- `PUT` Replace all current representations of the target resource with the request payload.
- `DELETE` Remove the specified resource.


### Highlighted 121 API Endpoints used by Cash-IM

Important!:- To get the id of the program, go to the program in the portal and check the url, e.g., `https://portal.demo.121.global/program/[id]/payment`

<details>
  <summary>financial-service-providers</summary>
  
  - `GET /api/financial-service-providers` - Get all Financial Service Providers

</details>

<details>
  <summary>financial-service-providers/intersolve-voucher</summary>
  
- `GET/api/financial-service-providers` Retrieve all Financial Service Providers.
- `GET/api/programs/{programId}/financial-service-providers/intersolve-voucher/instructions` Get Intersolve voucher instructions image for use in WhatsApp messages via Twilio.
- `POST /api/programs/{programId}/financial-service-providers/intersolve-voucher/instructions` Upload Intersolve voucher instructions image.

</details>

<details>
  <summary>instance</summary>
  

- `POST /api/scripts/reset` Reset the instance database. _Details about seed scripts and other inputs to follow._

</details>

<details>
  <summary>notifications</summary>

- `GET/api/notifications/{programId}/message-templates:` Retrieve all message templates for a program.
- `POST/api/notifications/{programId}/message-templates:` Create a message template.
- `DELETE/api/notifications/{programId}/message-templates/{type}:` Delete message template(s) by type and optionally by language.
- `PATCH/api/notifications/{programId}/message-templates/{type}/{language}:` Update message template.

</details>

<details>
  <summary>programs</summary>
  
- `POST/api/programs` Create a new program. _Details on Kobo creation to follow._
- `GET/api/programs/{programId}` Retrieve program details by ID.
- `DELETE/api/programs/{programId}` Delete a program and all related data.
- `PATCH/api/programs/{programId}` Update program details.
- `GET/api/programs/{programId}/fsp-configuration` Retrieve all ProgramFspConfigurationEntity for a specific program.
- `POST/api/programs/{programId}/fsp-configuration` Create a ProgramFspConfigurationEntity for a program.
- `PUT/api/programs/{programId}/fsp-configuration/{programFspConfigurationId}` Update ProgramFspConfigurationEntity.
- `POST/api/programs/{programId}/program-questions` Create program questions.
- `PATCH/api/programs/{programId}/program-questions/{programQuestionId}` Update a program question.
- `DELETE/api/programs/{programId}/program-questions/{programQuestionId}` Delete a program question and associated answers.

</details>

<details>
  <summary>programs/registrations</summary>
  
- `PATCH/api/programs/{programId}/registrations` Bulk update registrations via a CSV file.

</details>

<details>
  <summary>roles</summary>
  
- `GET/api/roles` Retrieve all user roles.
- `POST/api/roles` Create a new user role.
- `PUT/api/roles/{userRoleId}` Update an existing user role.
- `DELETE/api/roles/{userRoleId}` Delete a user role.

</details>

<details>
  <summary>users</summary>
  
- `GET/api/programs/{programId}/users/search` Search for a user based on their username.
- `POST/api/users` Register a new user.
- `DELETE/api/users/{userId}` Delete a user by their user ID.
- `POST/api/users/login` Log in an existing user.
- `PATCH/api/users/password` Reset a user password without needing the current password.

</details>

### Tips
- Note that for PATCH endpoints you do not need to fill all the fields in the body; you can only give the input on the things you want to change.
- Some FSPs can be configured per program using the FSP configuration _(only Excel?)_. For more information on how to use the API endpoint with Excel, read the documentation here: https://github.com/global-121/121-platform/wiki/Excel-payment-instructions-FSP


[Home Page](./Home) 