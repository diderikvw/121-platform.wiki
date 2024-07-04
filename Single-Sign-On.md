This page contains information about letting users log in via Single Sign-On (SSO).

At the moment, SSO has been implemented for use with Multi-Tenant Microsoft Entra ID. (Note: Has Multi-Tenancy been fully implemented, in the sense that a client can use multiple tenants with users that can then log into 121?)

To use SSO, you need to have a Client-ID from the Microsoft Entra ID App-Registration that was created for a 121 Platform instance.

**Important: Admin User Setup**

1. **User Creation:** Administrators must first add the user to the Microsoft group. After that, they should create the user in the 121 platform and assign the necessary roles.

2. **Error Handling:** If a user is not added to the Microsoft group, they will receive the error message: "User account does not exist in tenant and cannot access the application." The account must be added to the Microsoft group first. If a user who is not added to the 121 platform attempts to log in, they will be automatically logged out from Azure and redirected to the login page with the error message: "Unknown user account or authentication failed."

**iFrame User Handling**

1. **Pop-up Blockers:** If a user is accessing the 121 platform via an iFrame and pop-ups are blocked, the login button will be disabled and an error message will be displayed: "Please allow pop-up windows to login." This is particularly important for integration with Twilio Flex. See the [Twilio Flex Integration Wiki page](https://github.com/global-121/121-platform/wiki/Integrating-with-Twilio-Flex) for more details.

2. **Resolution:** Once the user allows pop-ups and refreshes the page, they will be able to log in successfully.

SSO is configured per instance using the ENV variables of both the 121 Portal and the 121 Service:

**121 Portal Configuration**
- `USE_SSO_AZURE_ENTRA`: `TRUE`
- `AZURE_ENTRA_CLIENT_ID`: `<the specific Client-ID>`
- `AZURE_ENTRA_TENANT_ID`: `<the specific Tenant-ID>`
- `AZURE_ENTRA_URL`: `<authority Azure AD URL>`

**121 Service Configuration**
- `AZURE_ENTRA_CLIENT_ID`: `<the specific Client-ID>`

For the Portal, some additional configuration is necessary to set the correct `Content-Security-Policy' values, see: [interfaces/READMEmd#content-security-policy-csp](../blob/main/interfaces/README.md#content-security-policy-csp)

**Types of Authentication Supported**

1. User Account is Part of the Tenant: The user account is directly added to the tenant and can access the application through SSO.

2. Non-Microsoft Account (e.g., GMail Account): For users who want to use a non-Microsoft account, create an Entra guest user.

3. Microsoft Personal Account: Users can log in using their Microsoft personal accounts by following the appropriate configuration in the Microsoft group.

---

For more information of the software architecture, see:

[[Software Architecture]]