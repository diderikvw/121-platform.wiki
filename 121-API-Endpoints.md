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


### Highlighted 121 API Endpoints


### This part will highlight some API endpoints that have been used as CVA-IM support

Tips:
- To get the id of the program, go to the program in the portal and check the url, e.g., `https://portal.demo.121.global/program/[id]/payment`

<details>
  <summary>financial-service-providers</summary>
  
  - `GET /api/financial-service-providers` - Get all Financial Service Providers

</details>

<details>
  <summary>financial-service-providers/intersolve-voucher</summary>
  
  - `GET /api/programs/{programId}/financial-service-providers/intersolve-voucher/instructions` - Get Intersolve voucher instructions image - used by Twilio to include in Whatsapp message
  - `POST /api/programs/{programId}/financial-service-providers/intersolve-voucher/instructions` - Post Intersolve voucher instructions image

</details>

<details>
  <summary>instance</summary>
  
  - `POST /api/scripts/reset` - Reset instance database
    - _Explanation of seed scripts and other inputs_

</details>

<details>
  <summary>notifications</summary>
  
  - `GET /api/notifications/{programId}/message-templates` - Get all message templates per program
  - `POST /api/notifications/{programId}/message-templates` - Create message template
  - `DELETE /api/notifications/{programId}/message-templates/{type}` - Delete message template(s) by type and optionally language
  - `PATCH /api/notifications/{programId}/message-templates/{type}/{language}` - Update message template

</details>

<details>
  <summary>programs</summary>
  
  - `POST /api/programs` - Create a program
    - _Explanation of creation from Kobo_
  - `GET /api/programs/{programId}` - Get program by id
  - `DELETE /api/programs/{programId}` - Delete program and all related data
  - `PATCH /api/programs/{programId}` - Update program
  - `GET /api/programs/{programId}/fsp-configuration` - Get all ProgramFspConfigurationEntity for a specific program
  - `POST /api/programs/{programId}/fsp-configuration` - Create ProgramFspConfigurationEntity for a program
  - `PUT /api/programs/{programId}/fsp-configuration/{programFspConfigurationId}` - Update ProgramFsPConfigurationEntity
  - `POST /api/programs/{programId}/program-questions` - Create program question
  - `PATCH /api/programs/{programId}/program-questions/{programQuestionId}` - Update program question
  - `DELETE /api/programs/{programId}/program-questions/{programQuestionId}` - Delete program question and related answers

</details>

<details>
  <summary>programs/registrations</summary>
  
  - `PATCH /api/programs/{programId}/registrations` - Bulk update registrations using a CSV file

</details>

<details>
  <summary>roles</summary>
  
  - `GET /api/roles` - Get all user roles
  - `POST /api/roles` - Create new user role
  - `PUT /api/roles/{userRoleId}` - Update existing user role
  - `DELETE /api/roles/{userRoleId}` - Delete existing user role

</details>

<details>
  <summary>users</summary>
  
  - `GET /api/programs/{programId}/users/search` - Search for user based on username
  - `POST /api/users` - Sign up new user
  - `DELETE /api/users/{userId}` - Delete user by userId
  - `POST /api/users/login` - Log in existing user
  - `PATCH /api/users/password` - Reset user password without current password

</details>

### Tips
- Note that for PATCH endpoints you do not need to fill all the fields in the body; you can only give the input on the things you want to change.
- Some FSPs can be configured per program using the FSP configuration _(only Excel?)_. For more information on how to use the API endpoint with Excel, read the documentation here: https://github.com/global-121/121-platform/wiki/Excel-payment-instructions-FSP


[Home Page](./Home) 