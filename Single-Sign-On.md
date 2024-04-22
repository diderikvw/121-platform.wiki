This page contains information about letting user log in via Single Sign-On (SSO).

At the moment SSO has been implemented for use with Single Tenant Microsoft Entra ID.

To use SSO you need to have a TenantID and ClientID from the Microsoft Entra ID App Registration that was created for a 121 Platform instance.

SSO is configured per instance in the .ENV file of both the 121 Portal and the 121 Service:

AZURE_ENTRA_CLIENT_ID

AZURE_ENTRA_TENANT_ID

For the 121 Portal there is additional .ENV variable that needs to be set:

USE_SSO_AZURE_ENTRA = true

To easily enable and disable SSO login, you can set this variable to true respectively false.

---

For more information of the software architecture, see:

[[Software Architecture]]