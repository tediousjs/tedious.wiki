The things that matter are:
* options.encrypt = true
* form the username to this format: userName@yourAzureDBUri (see below)
```javascript
{
  "userName": "username@yourAzureSqlInstanceName.database.windows.net",
  "password": ""
  "server": "yourAzureSqlInstanceName.database.windows.net",
  "options": {
    "database": "yourOwnDatabaseName",
    "encrypt": true,
  }
}
```