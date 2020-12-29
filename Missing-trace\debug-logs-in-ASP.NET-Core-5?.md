Missing the trace and debug logs in ASP.NET Core 5? 

Check your `appsettings.json`

The following is advised:

```json
{
  "Logging": {
    "IncludeScopes": false,
    "LogLevel": {
      "Default": "Trace",
      "Microsoft": "Warning",
      "Microsoft.Hosting.Lifetime": "Information"
    }
  },
  "AllowedHosts": "*"
}

```

 ⚠️  Make sure also to check any environment specific `appsettings.json`. Ex. `appsettings.development.json`  