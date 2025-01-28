This page contains information for IT to set up an App Registration in microsoft Azure, configure it and give certain users access. This is a prerequisite for [Single Sign On](https://github.com/global-121/121-platform/wiki/Single-Sign-On) to work.

## Setting up the app registration

- Go to your [Azure Portal](https://portal.azure.com/)
- Navigate to [App registrations](https://portal.azure.com/#view/Microsoft_AAD_RegisteredApps/ApplicationsListBlade)
- Click on 'New registration'
- Give the App a name, e.g. *'121-platform'* and select option *Integrate any other application you don't find in the gallery (Non-gallery)*
- Under 'Supported account types', select the option that fits your scenario. Select the 'Accounts in this organizational directory only' option if you only want to allow for access from your organization or "Accounts in any organizational directory" option if you want to allow for logging from external accounts. For security purposes, we recommend to use "Accounts in this organizational directory only"
- Under redirect URL, put: 
  - Under 'platform', select *'Single-page Application (SPA)'*
  - For the URL put: https://*yourSubDomain*.121.global/en-GB/auth-callback. Your subdomain is the text in your url between *portal.* and *.121.global*
- Click 'Register'
- Once done, get the 'Application (client) ID' and share with the 121 team.

## Set up API permissions

- Once the app registration has been set up, we need to configure API permissions
- Go to 'API Permissions' under manage
- Click on 'Add a permission'
  - Click 'Microsoft Graph'
  - Click 'Delegated permissions'
  - Select 'offline_access' and 'openid' under section 'OpenId permissions'
  - Click 'Add permissions'
- When done, click on 'Grant admin consent'

## Expose an API

- click on 'Expose an API' under manage
- Click 'add' after Application ID URI, and save the default Application ID URI
- Above 'Scopes', click 'Add a scope'
  - Under Scope name, type *User.read*
  - Under Who can consent?, Select *Admins and users*
  - Under Admin consent display name and under Admin consent description, type *User read*
  - Click 'Add scope'

## Give access to users
Once the app registration is configured, a corresponding 'Enterprise application' is also created

- go to [Enterprise applications](https://portal.azure.com/#view/Microsoft_AAD_IAM/StartboardApplicationsMenuBlade/~/AppAppsPreview) in the azure portal
- Select the Enterprise application with the name that corresponds with the App registration that you created earlier
- Under 'Manage', click on 'Users and groups'
- Click on 'Add user/group'
- Add the users (or group, if you have that configured) that you want to give access to 121

**Note:** These users also need to be added with the same email address to 121 separately, see [here](https://manual.121.global/users/add-users/) on how to do that.