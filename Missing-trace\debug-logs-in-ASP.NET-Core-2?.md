Missing the trace end debug logs in .NET Core 2? 

Check your `appsettings.json`

The following is advised:

```json
{
    "Logging": {
        "IncludeScopes": false,
        "LogLevel": {
            "Default": "Trace",
            "Microsoft": "Information"
        }
    }
}
```

 ⚠️  Make sure also to check any environment specific `appsettings.json`. Ex. `appsettings.development.json`  