# 121 API endpoints
Some configurations of the 121 platform can be executed through the 121 interface, for other configurations you need to use the 121 API endpoints.

The page where to find these endpoints can be accessed through:
- https://status.121.global/
- Navigate to instance you want to modify
- Click on `121-service | vx`, on the top right

## How to use 121 API endpoint
- Click on the API endpoint you want to use
- Click on `Try it out`
- Depending on type of endpoint, give input, eg:
  - Specific field that is asked for - might be required or not
  - Request body - an example is given already, which you can use to understand how the body should look like
- Click on `Execute`
- Review response
  - Response code
    - [Informational responses](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status#information_responses) (100 – 199)
    - [Successful responses](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status#successful_responses) (200 – 299)
    - [Redirection messages](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status#redirection_messages) (300 – 399)
    - [Client error responses](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status#client_error_responses) (400 – 499)
    - [Server error responses](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status#server_error_responses) (500 – 599)
    - Information from [first Google hit](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)
  - Response body
    - Might give you the details you are looking for :)

## Different HTTP request methods
There are different methods, the ones used by 121 API endpoints are listed here:
- `GET` - The GET method requests a representation of the specified resource. Requests using GET should only retrieve data.
- `POST` - The POST method submits an entity to the specified resource, often causing a change in state or side effects on the server.
- `PATCH` - The PATCH method applies partial modifications to a resource.
- `PUT` - The PUT method replaces all current representations of the target resource with the request payload.
- `DELETE` - The DELETE method deletes the specified resource.

Information from [first Google hit](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods)

## Highlight of 121 API endpoints
### financial-service-providers
- `GET /api/financial-service-providers` - Get all Financial Service Providers

### instance
- `POST /api/scripts/reset` - Reset instance database
  - _Explanation of seed scripts and other inputs_

### notifications
- `GET /api/notifications/{programId}/message-templates` - Get all message templates per program
- `POST /api/notifications/{programId}/message-templates` - Create message template
- `DELETE /api/notifications/{programId}/message-templates/{type}` - Delete message template(s) by type and optionally language
- `PATCH /api/notifications/{programId}/message-templates/{type}/{language}` - Update message template

### programs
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

### programs/registrations
- `PATCH /api/programs/{programId}/registrations` - Bulk update registrations using a CSV file

### roles
- `GET /api/roles` - Get all user roles
- `POST /api/roles` - Create new user role
- `PUT /api/roles/{userRoleId}` - Update existing user role
- `DELETE /api/roles/{userRoleId}` - Delete existing user role

### users
- `GET /api/programs/{programId}/users/search` - Search for user based on username
- `POST /api/users` - Sign up new user
- `DELETE /api/users/{userId}` - Delete user by userId
- `POST /api/users/login` - Log in existing user

## Tips
- Note that for PATCH endpoint you do not need to fill all the fields in the body, you can only give the input on the things you want to change
- Some FSPs _(only Excel?)_ can be configured per program, with the FSP configuration. For Excel, read more documentation how to use the API endpoint here: https://github.com/global-121/121-platform/wiki/Excel-payment-instructions-FSP


# FAQ

## Topic X
- Creation of program fails, what can I check?
  - No (dropdown) answer has been set to None / NaN
  - Admin role has been set up in the instance
- Kobo Connect does not work, what can I check?
  - select_one / dropdown questions have a default answer (??)
  - phoneNumber should always be part of the payload (can be empty if allowEmptyPhoneNumber is set to true)
- Can I do deduplication on name?
  - xxx
