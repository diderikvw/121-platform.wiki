This page contains information about letting user log in via Single Sign-On (SSO).

At the moment SSO has been implemented for use with Single Tenant Microsoft Entra ID.

To use SSO you need to have a Tenant-ID and Client-ID from the Microsoft Entra ID App-Registration that was created for a 121 Platform instance.

SSO is configured per instance using the `ENV`-variables of both the [121 Portal](https://github.com/global-121/121-platform/blob/main/interfaces/Portal/.env.example#L23-L29) and the [121 Service](https://github.com/global-121/121-platform/blob/main/services/.env.example#L87-L94):

- `USE_SSO_AZURE_ENTRA`: `TRUE`
- `AZURE_ENTRA_CLIENT_ID`: `<the specific Client-ID>`
- `AZURE_ENTRA_TENANT_ID`: `<the specific Tenant-ID>`

For the Portal, some additional configuration is necessary to set the correct `Content-Security-Policy' values, see: [interfaces/READMEmd#content-security-policy-csp](https://github.com/global-121/121-platform/blob/main/interfaces/README.md#content-security-policy-csp)

---

For more information of the software architecture, see:

[[Software Architecture]]