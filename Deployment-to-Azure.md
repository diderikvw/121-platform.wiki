# How To Deploy the 121-platform to Azure

- Create the necessary (Azure) resources  
  Remember to add appropriate Tags to every newly created resource! (i.e. `group=121`, `client`,`ownerEmail`, etc.)

  - Create new database/schema

    - Go to: <https://portal.azure.com/#view/HubsExtension/BrowseResource/resourceType/Microsoft.DBforPostgreSQL%2Fservers>
    - Select the prefered database-resource
    - Go to "Settings / Databases"
    - Click "**+ Add**"
    - Set a name, click "**Save**"
    - Click "**Connect**" next to the created database;
    - Run query: `CREATE SCHEMA IF NOT EXISTS "121-service";`

  - Create ApplicationInsights + log-analytics workspace

    - Go to: <https://portal.azure.com/#create/Microsoft.AppInsights>
    - Fill in the required fields

  - Create Azure App Service for 121-service

    - Go to: <https://portal.azure.com/#create/Microsoft.WebSite>
    - Fill in the required fields.
    - Set "Publish" to "`Code`"
    - Set "Runtime stack" to "Node" (with a version that matches [`services/121-service/.node-version`](https://github.com/global-121/121-platform/blob/master/services/121-service/.node-version)-file)
    - Continue to "Deployment"
    - Set "GitHub Actions settings / Continuous deployment" to "Disabled" (will be handled by GitHub Action workflow-file)
    - Continue to "Monitoring"
    - Enable Application Insights and set it to the previously created resource

  - Create Interface - Portal/Register/~~Verify~~: Azure Static Web App

    - Go to: <https://portal.azure.com/#create/Microsoft.StaticApp>
    - Fill in the required fields.
    - Set "Plan type" to "Standard"
    - Set "Deployment details / Source" to "Other" (will be handled by GitHub Action workflow-file)

- Create the new credentials/secrets

  - Create Twilio sub-account
    - Go to: <https://console.twilio.com/us1/account/manage-account/subaccounts>
    - Click "**Create subaccount**"
    - Give it the name of the client
    - Note down the `SID`-value
  - Create Twilio Messaging Service
    - Go to: <https://console.twilio.com/us1/service/sms/create>
    - Click "**Create Messaging Service**"
    - Fill in the required fields.

  - Create secrets (passwords for default users, `RESET_SECRET`, `SECRETS_121_SERVICE_SECRET` etc)
    - For example using the Bitwarden Generator.

  - 


---

- Configure the 121-service `ENV`-variables

  - Go to the App Service resource in Azure Portal
  - Go to "Configuration"
  - Use the "Advanced edit"-feature
  - Add all necessary `ENV`-variables.  
    Re-use/copy selectively from the "Advanced edit"-output of the "Staging/Test/Other-client" App Service
    See: [`services/.env.example`](https://github.com/global-121/121-platform/blob/master/services/.env.example) for all possible variables and their explanations.
  - Save these changes.

- Configure the 121-service CORS-settings
  - Go to the App Service resource in Azure Portal
  - Go to "API" / "CORS"
  - Enable "**Enable Access-Control-Allow-Credentials**"
  - Set the following as the "Allowed Origins":
    - `https://<client>.121.global`
    - `https://*.<client>.121.global`
    - `https://<app-service-hostname>.azurewebsites.net`
  - Click "**Save**"

---

- Create the build/deploy-workflow files

  - Copy only relevant workflow files from `.github/workflows/deploy_staging_*.yml` (or from another `client-*`).
    Where `client-X` is an existing reference-instance, and `client-Y` is the instance-to-be-created.

    ```sh
    cp .github/workflows/deploy_client-X_all.yml .github/workflows/deploy_client-Y_all.yml
    cp .github/workflows/deploy_client-X_service.yml .github/workflows/deploy_client-Y_service.yml

    # only if applicable:
    cp .github/workflows/deploy_client-X_portal.yml .github/workflows/deploy_client-Y_portal.yml

    # only if applicable:
    cp .github/workflows/deploy_client-X_register.yml .github/workflows/deploy_client-Y_register.yml

    # only if applicable:
    cp .github/workflows/deploy_client-X_verify.yml .github/workflows/deploy_client-Y_verify.yml

    ```

  - Edit these files to...

    - Align their `name`-properties. (Set the clients name for all)
    - Set the `environment` to `client-Y` (this secrets-enviroment can be created later)
    - Set the `AZURE_WEBAPP_NAME` to the name of the Azure App Service
    - For all interfaces:
      - Set the `NG_AI_IKEY`, `NG_AI_ENDPOINT`, `APPLICATIONINSIGHTS_CONNECTION_STRING` to their applicable values
      - Set the `NG_URL_121_SERVICE_API` to the external, public URL of the Azure App Service (`https://client-Y.121.global/api`)
    - Merge these files into the `master`-branch of the `121-platform`-repository.

  - Create a new GitHub "environment" to contain deployment secrets

    - Go to: <https://github.com/global-121/121-platform/settings/environments/new>
    - Add a new environment named `client-Y` (where `Y` is the name of the client)
    - Set the "Deployment branches" to "Protected branches"
    - Add the environments secrets:
      - `AZURE_WEBAPP_PUBLISH_PROFILE`  
        You can find this in the Azure resource "Overview"-page when clicking "Download Publish profile".  
        You need the full contents of this downloaded file.
      - `AZURE_STATIC_WEB_APPS_API_TOKEN_PORTAL`  
        You can find this in the Azure resource "Overview"-page when clicking on "Manage deployment token"
      - `AZURE_STATIC_WEB_APPS_API_TOKEN_REGISTER` (if necessary)
        You can find this in the Azure resource "Overview"-page when clicking on "Manage deployment token"
      - `AZURE_STATIC_WEB_APPS_API_TOKEN_VERIFY` (if necessary)
        You can find this in the Azure resource "Overview"-page when clicking on "Manage deployment token"

---

- Connect sub-domain(s) to 121-service:

  - Go to the Azure resource "Settings / Custom domains"-page
  - Click "**+ Add custom domain**"
  - Set "Domain provider" to "All other domain services"
  - Set "Domain" to the preferred `client-Y.121.global` value
  - Use the provided details to set the required DNS-records for the `121.global` domain.

- Connect sub-domain(s) to interface(s) Portal/Register/~~Verify~~:
  - Go to the Azure resource "Settings / Custom domains"-page
  - Click "**+ Add / Custom domain on other DNS**"
  - Set "Domain name" to the preferred `<interface>.client-Y.121.global` value
  - Use the provided details to set the required DNS-records for the `121.global` domain.

---
