# How To Deploy the 121-platform to Azure

## Prepare client-specific names/secrets/credentials

- Define the client-name.
  The `instance-hostname` will become: `https://<client-name>.121.global`.

  As a naming-convention, for Red Cross/Red Crescent entities, we use the `<country-name>.121.global` convention.
  Country-names will be in `lowercase-with-dashes` and spelled as seen on the main-navigation of the [IFRC GO website](https://go.ifrc.org/), or using the API: <https://goadmin.ifrc.org/api/v2/country/?record_type=1&is_deprecated=false&is_nationalsociety=true&limit=500>

- Create 121-platform secrets:
  Use a (temporary!) local `.env.<client-name>`-file to store these secrets locally.
  See: [`services/.env.example`](https://github.com/global-121/121-platform/blob/main/services/.env.example) for all possible variables and their explanations.

- Store these instance-specific secrets in Bitwarden:

  - Name: "121 Instance - client: `<client-name>` - Secrets"
  - Username: Use `USERCONFIG_121_SERVICE_EMAIL_ADMIN`
  - Password: Use `USERCONFIG_121_SERVICE_PASSWORD_ADMIN`
  - URL(s): `<instance-hostname>`, `https://portal.<instance-hostname>/`
  - Store as "Custom (hidden) fields":
    - `RESET_SECRET`, `SECRETS_121_SERVICE_SECRET`
    - `POSTGRES_USER`, `POSTGRES_PASSWORD`
    - Any additional FSP-specific credentials

- Create Twilio credentials

  - Create Twilio sub-account

    - Go to: <https://console.twilio.com/us1/account/manage-account/subaccounts>
    - Click "**Create sub-account**"
    - Give it the name of the client
    - Note down the `SID`-value (starts with "`AC`") as `TWILIO_SID` in the `.env`-file
    - Open the sub-account's console and copy the "Auth Token" as `TWILIO_AUTHTOKEN` in the `.env`-file

  - Create Twilio Messaging Service
    - Go to: <https://console.twilio.com/us1/service/sms/create>
    - Make sure to use the Twilio Console from the main-account (NOT the sub-account)
    - Click "**Create Messaging Service**"
    - Fill in the required fields.
    - Setup senders:
      - Buy a Dutch phonenumber and attach is to that Messaging Service
      - Setup an Alphanumeric number if needed. (Check this page https://help.twilio.com/articles/223133767-International-support-for-Alphanumeric-Sender-ID)
      - Buy setup a Whatsapp phonenumber if needed
    - Note down the "Messaging Service `SID`"-value (starts with "`MG`") as `TWILIO_MESSAGING_SID` in the `.env`-file
    - Set the "Incoming messages" / "Send a webhook" / "Request URL" to: (when applicable)
      `<instance-hostname>/api/notifications/whatsapp/incoming#rp=5xx,ct`
    - Set the "Delivery Status Callback" / "Callback URL" to:
      `<instance-hostname>/api/notifications/whatsapp/status#rp=5xx,ct` or;
      `<instance-hostname>/api/notifications/sms/status#rp=5xx,ct` (when applicable)
    - After finishing set-up, note down "Messaging Service SID" as `TWILIO_MESSAGING_SID` in the `.env`-file

## Create the Azure-resources

Remember to add appropriate Tags to every newly created resource! (i.e. `group=121`, `client`,`ownerEmail`, etc.)

- Create new database/schema

  - Go to: <https://portal.azure.com/#view/HubsExtension/BrowseResource/resourceType/Microsoft.DBforPostgreSQL%2Fservers>
  - Select the preferred database-resource
  - Go to "Settings / Databases"
  - Click "**+ Add**"
  - Set a name, click "**Save**"
  - Click "**Connect**" next to the created database;
    Use the 'master user/password' for the specified database.
  - Run the following queries (line by line):
    With the values from the `.env`-file for:

    - `POSTGRES_USER` for "`username`"
    - `POSTGRES_PASSWORD` for "`password`"
    - `POSTGRES_DBNAME` for "`db-name`"

    ```sql
    CREATE SCHEMA IF NOT EXISTS "121-service";
    CREATE ROLE "username" LOGIN PASSWORD 'password';
    GRANT ALL PRIVILEGES ON DATABASE "db-name" TO "username";
    GRANT ALL PRIVILEGES ON SCHEMA "121-service" TO "username";
    ALTER DEFAULT PRIVILEGES IN SCHEMA "121-service" GRANT ALL PRIVILEGES ON TABLES TO "username";
    ALTER DEFAULT PRIVILEGES IN SCHEMA "121-service" GRANT ALL PRIVILEGES ON SEQUENCES TO "username";
    ```

- Create ApplicationInsights + log-analytics workspace

  - Go to: <https://portal.azure.com/#create/Microsoft.AppInsights>
  - Fill in the required fields; Use the naming convention: `121-<client-name>`
  - Note down the "Connection String" as `APPLICATIONINSIGHTS_CONNECTION_STRING`, `APPLICATION_INSIGHT_ENDPOINT` and APPLICATION_INSIGHT_IKEY in the `.env`-file.

- Create Azure App Service for the 121-service API

  - Go to: <https://portal.azure.com/#create/Microsoft.WebSite>
  - Fill in the required fields; Use the naming convention: `121-<client-name>`
  - Set "Publish" to "`Code`"
  - Set "Runtime stack" to "Node" (with a version that matches [`services/121-service/.node-version`](https://github.com/global-121/121-platform/blob/main/services/121-service/.node-version)-file)
  - Continue to "Deployment"
  - Set "GitHub Actions settings / Continuous deployment" to "Disabled" (will be handled by GitHub Action workflow-file)
  - Continue to "Monitoring"
  - Enable Application Insights and set it to the previously created resource

- Create Azure Static Web App(s) for the interface(s): Portal/Register/~~Verify~~

  - Go to: <https://portal.azure.com/#create/Microsoft.StaticApp>
  - Fill in the required fields; Use the naming convention: `121-<portal/register/verify>-<client-name>`
  - Set "Plan type" to "Standard"
  - Set "Deployment details / Source" to "Other" (will be handled by GitHub Action workflow-file)

---

## Configure the 121-service

- Configure the 121-service `ENV`-variables

  - Go to the App Service resource in Azure Portal
  - Go to "Configuration"
  - Use the "Advanced edit"-feature
  - Add all necessary `ENV`-variables. Use the previously created `.env.<client-name>`-file.
  - Also add:
    - `WEBSITE_RUN_FROM_PACKAGE` with value "`1`"
    - `WEBSITE_LOAD_CERTIFICATES` with value "`*`"
    - Set all `MOCK_*`-flags for FSPs to "`TRUE`" (Or to production-settings when already known)
  - Save these changes.

- Configure the 121-service `CORS`-settings

  - Go to the App Service resource in Azure Portal
  - Go to "API" / "CORS"
  - Enable "**Enable Access-Control-Allow-Credentials**"
  - Set the following as the "Allowed Origins":
    - `https://<client-name>.121.global`
    - `https://*.<client-name>.121.global`
    - `https://121-<client-name>.azurewebsites.net`
  - Click "**Save**"

- Enable logging(Docker logs) for the 121-service
  - Go to the App Service resource in Azure Portal
  - Go to "Monitoring / App Service Logs"
  - Set "Application logging" to "File System"
  - Fill in all required fields
  - Click "**Save**"

---

## Connect sub-domain(s) to Azure-resources

### Connect the 121-service

- Go to the app service Azure resource "Settings / Custom domains"-page
- Click "**+ Add custom domain**"
- Set "Domain provider" to "All other domain services"
- Set "Domain" to the preferred `<client-name>.121.global` value
- Use the provided details to set the required DNS-records.

### Connect the interface(s)

- Go to the Azure resource "Settings / Custom domains"-page
- Click "**+ Add / Custom domain on other DNS**"
- Set "Domain name" to the preferred value:
  - "`portal.<client-name>.121.global`"
  - "`register.<client-name>.121.global`"
  - "`verify.<client-name>.121.global`"
- Use the provided details to set the required DNS-records.

---

## Set up build/deployment-workflow in GitHub

- Create a new GitHub "environment" to contain deployment secrets

  - Go to: <https://github.com/global-121/121-platform/settings/environments/new>
  - Add a new environment named `client-Y` (where `Y` is the name of the client)
  - Set the "Deployment branches" to "Protected branches"
  - Add the environments secrets:
    - `AZURE_WEBAPP_PUBLISH_PROFILE`
      You can find this in the Azure resource "Overview"-page when clicking "Download Publish profile".
      You need the full contents of this downloaded file.
    - Azure Static Web App Deploy-token(s):  
      You can find these in each Azure resource's "Overview"-page when clicking on "Manage deployment token".
      - `AZURE_STATIC_WEB_APPS_API_TOKEN_PORTAL` For the Portal to be used.
      - (optional) `AZURE_STATIC_WEB_APPS_API_TOKEN_REGISTER` - Only when the Register/PA-App will be used.
      - (optional) `AZURE_STATIC_WEB_APPS_API_TOKEN_VERIFY` - Only when the Verify/AW-App will be used.

- Copy only relevant workflow files from `.github/workflows/deploy_staging_*.yml` (or from another `client-*`).
  Where `client-X` is an existing reference-instance, and `client-Y` is the instance-to-be-created.

  ```sh
  cp .github/workflows/deploy_client-X_all.yml .github/workflows/deploy_client-Y_all.yml
  cp .github/workflows/deploy_client-X_service.yml .github/workflows/deploy_client-Y_service.yml
  cp .github/workflows/deploy_client-X_portal.yml .github/workflows/deploy_client-Y_portal.yml

  # only if applicable:
  cp .github/workflows/deploy_client-X_register.yml .github/workflows/deploy_client-Y_register.yml

  # only if applicable:
  cp .github/workflows/deploy_client-X_verify.yml .github/workflows/deploy_client-Y_verify.yml

  ```

- Edit these files to...

  - Align their `name`-properties. (Set the clients name for all)
  - Set the `environment` to `client-Y` (this GitHub-environment can be created later)
  - For the 121-service:
    - Set the `AZURE_WEBAPP_NAME` to the name of the Azure App Service
  - For all interfaces:
    - (optional) Set the `envIcon` value. [Convert an `.ico`-file](https://rodekruis.github.io/browser-tools/image-to-data-url/) and only include the `base64`-part.
    - Set the `envContentSecurityPolicy` value to enable/support all required features. (See "Server-side Configuration" in [`interfaces/README.md`](https://github.com/global-121/121-platform/blob/main/interfaces/README.md#server-side-configuration)).
    - Set the `NG_AI_IKEY` can be found as Instrumentation Key in the static webapp, `NG_AI_ENDPOINT`, `APPLICATIONINSIGHTS_CONNECTION_STRING` to their applicable values
    - Set the `NG_URL_121_SERVICE_API` to the external, public URL of the Azure App Service (`https://<client-name>.121.global/api`)
  - Merge these files into the `main`-branch of the `121-platform`-repository.

---

## Set up monitoring with Azure Application Insights

### Create monitoring Dashboard

- Download an existing dashboard as a `JSON`-file
- Edit all names/references/identifiers to match the new instance. For example:
  - Replace `121-<existing-client-name>` with `121-<new-client-name>`
  - Replace `<existing-client-name>.121` with `<new-client-name>.121`
  - Replace the existing human readable client name 
- Go to an existing "Azure Shared Dashboard"
- Click "**⇡ Upload**"
- Make additional adjustments to (sub-)titles/queries
- Click "**Share**" and include the appropriate resource-group + tags

### Set up notifications for critical errors

- Go to the previously created "Application Insights"-resource of the instance
- Go to the "Monitoring / Alerts" page
- Click the "**Alert rules**" button
- Click the "**+ Add**" button
- Set "Signal name" to "Custom log search"
- Set the following "Search query": `requests | union exceptions | where resultCode == 500 or severityLevel > 3`
- Set under "Alert logic" the "Operator" to `Greater than or equal to` "Threshold value" to `1`
- On the "Actions" step, with "**+ Select action groups**" select: "121 Azure Services Monitoring"
- Fill in all other steps/properties where necessary. (Including "Tags")

---

### Update 121-Platform Status page

- Edit [status/index.html](https://github.dev/global-121/status/blob/main/index.html)
- Duplicate a `<section>` from a similar instance
- Update all names/titles/URLs/other references for the new `client-name` instance
- Merge the changes into `main`

---

### Deploying code to the newly created instance

- When you have merged in the newly created workflow files you'll be able to deploy to the new instance
- It's good to note that if you want to deploy a release branch, you should create a new release. As the 'old' releases don't contain the .yml files
- If you cant or don't want to do this, there's the possibility to deploy the main branch. But this is less preferred

# Development/Demo purposes only

## Deploy the (third-party) Mock-service manually
- Create an App Service in Azure
- Add the following `ENV`-variables:
  - `APP_TITLE`
  - `ENV_ICON`
  - `ENV_NAME`
  - `MOCK_SERVICE_URL` Should be the same as the URL of the app-service with trailing `/`
  - `NODE_ENV`
- In VSCode (locally):
  - Open the folder `services/mock-service`
  - Run `npm install` (Not in Docker)
  - Install the extension "Azure Tools"(`ms-vscode.vscode-node-azure-pack`) or "Azure App Services"(`ms-azuretools.vscode-azureappservice`)
  - Login to Azure for these extensions
  - Under `Resources` → `App Services` right click the name of the App Service you want to deploy to (`121-mock`)
  - Select `Deploy to Web App..`
  - Ensure that it does not exclude the node_modules folder (Check .vscode folder)
  - Wait for a few minutes
