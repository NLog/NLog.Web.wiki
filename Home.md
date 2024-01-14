![NLog](https://nlog-project.org/images/NLog.png)

[![Version](https://img.shields.io/nuget/v/NLog.Web.AspNetCore?label=nuget%20%28ASP.NET%20Core%29)](https://www.nuget.org/packages/NLog.Web.AspNetCore)
[![Version](https://img.shields.io/nuget/v/NLog.Web?label=nuget%20%28ASP.NET%29)](https://www.nuget.org/packages/NLog.Web)

Welcome to the NLog.Web wiki!

## Getting started with ASP.NET Core

- [Getting started with ASP.NET Core 6](https://github.com/NLog/NLog/wiki/Getting-started-with-ASP.NET-Core-6). See also [Missing the trace/debug logs in ASP.NET Core 6?](https://github.com/NLog/NLog.Web/wiki/Missing-trace%5Cdebug-logs-in-ASP.NET-Core-6%3F)
- [Getting started with ASP.NET Core 5](https://github.com/NLog/NLog/wiki/Getting-started-with-ASP.NET-Core-5). See also [Missing the trace/debug logs in ASP.NET Core 5?](https://github.com/NLog/NLog.Web/wiki/Missing-trace%5Cdebug-logs-in-ASP.NET-Core-5%3F)
- [Getting started with ASP.NET Core 3](https://github.com/NLog/NLog/wiki/Getting-started-with-ASP.NET-Core-3). See also [Missing the trace/debug logs in ASP.NET Core 3?](https://github.com/NLog/NLog.Web/wiki/Missing-trace%5Cdebug-logs-in-ASP.NET-Core-3%3F)
- [Supported layout renderers for ASP.NET Core](https://nlog-project.org/config/?tab=layout-renderers&search=package:nlog.web.aspnetcore) 
- [HTTP-Request-Logging](HTTP-Request-Logging)
- [NLog configuration with appsettings.json](https://github.com/NLog/NLog.Extensions.Logging/wiki/Home/NLog-configuration-with-appsettings.json)
- [NLog properties with Microsoft Extension Logging](https://github.com/NLog/NLog.Extensions.Logging/wiki/NLog-properties-with-Microsoft-Extension-Logging)
- [Capture System.Diagnostics.Activity.Current with NLog](https://github.com/NLog/NLog.DiagnosticSource)

## Getting started with ASP.NET MVC Classic

- ASP.NET MVC Legacy applications should use [NLog.Web](https://www.nuget.org/packages/NLog.Web)-nuget-package for all version of .NET Framework.
- [Supported layout renderers for ASP.NET](https://nlog-project.org/config/?tab=layout-renderers&search=package:nlog.web)
- [HTTP-Request-Logging](HTTP-Request-Logging)
- NLog 5.0 requires that NLog.config must include NLog.Web in extensions:
```xml
  <!-- enable ASP.NET layout renderers -->
  <extensions>
    <add assembly="NLog.Web"/>
  </extensions>
```

For general usage of NLog:  [NLog wiki](https://github.com/NLog/NLog/wiki)