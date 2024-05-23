This page contains information about letting users log in via Single Sign-On (SSO).

At the moment, SSO has been implemented for use with Multi-Tenant Microsoft Entra ID.

To use SSO, you need to have a Client-ID from the Microsoft Entra ID App-Registration that was created for a 121 Platform instance.

Important: Admin User Setup

User Creation: Administrators must first create users in the 121 platform and assign the necessary permissions.
Error Handling: If a user who is not added to the 121 platform attempts to log in, they will be automatically logged out from Azure and redirected to the login page with the error message: "Unknown user account or authentication failed."
iFrame User Handling

Pop-up Blockers: If a user is accessing the 121 platform via an iFrame and pop-ups are blocked, the login button will be disabled and an error message will be displayed: "Please allow pop-up windows to login."
Resolution: Once the user allows pop-ups and refreshes the page, they will be able to log in successfully.
SSO is configured per instance using the ENV variables of both the [121 Portal](https://chatgpt.com/c/3870f3d7-a0fe-4e83-bab1-9597e2bf46f4#) and the [121 Service](https://chatgpt.com/c/3870f3d7-a0fe-4e83-bab1-9597e2bf46f4#):

- `USE_SSO_AZURE_ENTRA`: `TRUE`
- `AZURE_ENTRA_CLIENT_ID`: `<the specific Client-ID>`
- `AZURE_ENTRA_TENANT_ID`: `<the specific Tenant-ID>`
- `AZURE_ENTRA_DOMAINS`: `<comma-separated list of allowed domains>`
- `AZURE_ENTRA_URL`: `<authority Azure AD URL>`

For the Portal, some additional configuration is necessary to set the correct `Content-Security-Policy' values, see: [interfaces/READMEmd#content-security-policy-csp](../blob/main/interfaces/README.md#content-security-policy-csp)

---

For more information of the software architecture, see:

[[Software Architecture]]