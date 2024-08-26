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

<style>
  .objective-title {
    font-size: 1.5em;
    font-weight: bold;
  }
</style>

<details>
  <summary class="objective-title">Objective</summary>
  
  ### Implementation Support
  - **Configuration:** Assistance with configuring programs, users, Kobo-Connect, etc.
    - Provide feedback and suggest improvements for Kobo forms.
  - **Training and Demos:** Conduct training sessions and product demonstrations.

  ### Development of Additional Features
  - **Light Development:** Contribute to developing additional features such as the EspoCRM-121 extension.

  ### Product Improvement
  - Leverage knowledge from CVA implementations to enhance the 121 product.

</details>

[Home Page](./Home) 