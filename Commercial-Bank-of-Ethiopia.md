This page contains information about configuring the Commercial Bank of Ethiopia (CBE) FSP integration in a 121 Platform Instance.

## Configure Environment Variables
TODO: add required .env settings

## Configure Credentials via Program FSP Configurations
The client will have received authentication credentials (a username and password) for production use, to be configured for a program, or to be used for all their programs. This username and password needs to be configured for every program that uses the CBE FSP integration.

### Configure username

To configure the username use the API call `POST /api/programs/{programId}/fsp-configuration` with following payload as body to configure it for specific program:

```
{
  "fspId": 14,
  "name": "username",
  "value": "[username]"
}
```

Replace [username] with the username that the client provided.

### Configure password
To configure the password use the API call `POST /api/programs/{programId}/fsp-configuration` with following payload as body to configure it for specific program:

```
{
  "fspId": 14,
  "name": "password",
  "value": "[password]"
}
```

Replace [password] with the password that the client provided.



*** If there is no configured username and password for the program then the payment is going to fail for PAs and it will display an error message about this on the screen. ***
