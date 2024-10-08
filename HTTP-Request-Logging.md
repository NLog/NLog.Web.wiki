> ⚠️ HTTP Logging can potentially log personally identifiable information (PII). Consider the risk and avoid logging sensitive information.

# Contents
- [ASP.NET Core - UseHttpLogging introduced with .NET6](#usehttplogging-introduced-with-net6)
- [ASP.NET Core - UseW3CLogging introduced with .NET6](#usew3clogging-introduced-with-net6)
- [ASP.NET Core - Request Logging Middleware introduced with NLog v5](#request-logging-middleware-introduced-with-nlog5)
- [ASP.NET Classic - Request Logging HttpModule introduced with NLog v5](#request-logging-httpmodule-introduced-with-nlog5)
- [ASP.NET Core - Response Body Logging Middleware](https://github.com/NLog/NLog.Web/wiki/HTTP-Response-Body-Capture)

## UseHttpLogging introduced with NET6
.NET 6 includes a middleware implementation that captures HTTP request context as LogEvent Properties.

Use the [LoggingFields](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.httplogging.httploggingfields?view=aspnetcore-6.0)-property to control how much data to capture in the logging. Notice `RequestBody` and `ResponseBody` has performance implications, as it requires buffering the entire body.

The logger category-name become `Microsoft.AspNetCore.HttpLogging.HttpLoggingMiddleware`

```c#
public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
{
    app.UseHttpLogging();

}

public void ConfigureServices(IServiceCollection services)
{
    services.AddHttpLogging(logging =>
    {
        // Customize HTTP logging here.
        logging.LoggingFields = HttpLoggingFields.All;
        logging.RequestHeaders.Add("My-Request-Header");
        logging.ResponseHeaders.Add("My-Response-Header");
        logging.MediaTypeOptions.AddText("application/javascript");
        logging.RequestBodyLogLimit = 4096;
        logging.ResponseBodyLogLimit = 4096;
    });
}
```

This can be combined with [NLog JsonLayout](https://github.com/NLog/NLog/wiki/Jsonlayout) to output the HTTP-request/response in structured format:

```xml
<nlog>
     <targets>
         <target type="file" name="http-file" filename="HttpRequests-JSON.log">
             <layout type="JsonLayout" includeEventProperties="true" includeScopeProperties="true" excludeProperties="${originalformat}" />
         </target>
     </target>
     <rules>
         <rule logger="Microsoft.AspNetCore.HttpLogging.HttpLoggingMiddleware" minLevel="Trace" writeTo="http-file" />
     </rules>
</nlog>
```

Notice the Microsoft HttpLoggingMiddleware outputs both a request-LogEvent and response-LogEvent for each HttpRequest. This can be changed to a single logevent by setting the option [CombineLogs = true](https://learn.microsoft.com/aspnet/core/fundamentals/http-logging/#combinelogs).

Notice the Microsoft HttpLoggingMiddleware will react to all requests (including `.css` + `.js`). These can be filtered away by using [IHttpLoggingInterceptor](https://learn.microsoft.com/aspnet/core/fundamentals/http-logging/#ihttplogginginterceptor)

See also: https://docs.microsoft.com/en-us/aspnet/core/fundamentals/http-logging/?view=aspnetcore-6.0

## UseW3CLogging introduced with NET6
.NET 6 includes a middleware implementation that captures HTTP request context and writes to LogFile in W3C Extended Log Format.

Use the [LoggingFields](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.httplogging.w3cloggingfields?view=aspnetcore-6.0)-property to control how much data to capture in the logging.

```c#
public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
{
    app.UseW3CLogging();

}

public void ConfigureServices(IServiceCollection services)
{
    services.AddW3CLogging(logging =>
    {
       // Log all W3C fields
       logging.LoggingFields = W3CLoggingFields.All;
       logging.FileSizeLimit = 5 * 1024 * 1024;
       logging.RetainedFileCountLimit = 2;
       logging.FileName = "MyLogFile";
       logging.LogDirectory = @"C:\logs";
       logging.FlushInterval = TimeSpan.FromSeconds(2);
    });
}
```

See also: https://docs.microsoft.com/en-us/aspnet/core/fundamentals/w3c-logger/?view=aspnetcore-6.0

## Request Logging Middleware introduced with NLog5
Install NLog.Web.AspNetCore nuget-package and activate the middleware like this (`Startup.cs`):

```c#
public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
{
   app.UseMiddleware<NLog.Web.NLogRequestLoggingMiddleware>();
}
```

Configure W3C Log-File with [W3CExtendedLogLayout](https://github.com/NLog/NLog/wiki/W3CExtendedLogLayout) like this in NLog.config:

```xml
<nlog throwConfigExceptions="true">
  <extensions>
    <add assembly="NLog.Web.AspNetCore"/>
  </extensions>
  <targets>
    <target type="file" name="w3c-file" filename="HttpRequests-W3C.log">
         <layout type="W3CExtendedLogLayout"/>
    </target>
  </targets>
  <rules>
     <logger name="NLogRequestLogging" minLevel="Debug" writeTo="w3c-file" final="true" />
  </rules>
</nlog>
```

Configure JSON Log-File with [JsonLayout](https://github.com/NLog/NLog/wiki/JsonLayout) like this in NLog.config:

```xml
<nlog throwConfigExceptions="true">
  <extensions>
    <add assembly="NLog.Web.AspNetCore"/>
  </extensions>
  <targets>
    <target type="file" name="http-file" filename="HttpRequests-JSON.log">
        <layout xsi:type="JsonLayout" includeAllProperties="true" maxRecursionLimit="1">
          <attribute name="timestamp" layout="${date:format=o}" />
          <attribute name="loglevel" layout="${level}" />
          <attribute name="url" layout="${aspnet-request-url}" />
          <attribute name="exception" layout="${exception:format=tostring}" />
        </layout>
    </target>
  </targets>
  <rules>
     <logger name="NLogRequestLogging" minLevel="Debug" writeTo="http-file" final="true" />
  </rules>
</nlog>
```

Note to include the HTTP Request Duration, then one can use `${aspnet-request-duration}` that outputs total milliseconds. See also [NLog.Web.AspNetCore LayoutRenderers](https://nlog-project.org/config/?tab=layout-renderers&search=package:nlog.web.aspnetcore)

Note to include the HTTP Posted Body, then one can use `${aspnet-request-posted-body}` together with [NLogRequestPostedBodyMiddleware](https://github.com/NLog/NLog/wiki/AspNet-Request-posted-body-layout-renderer).

## Request Logging HttpModule introduced with NLog5
Install NLog.Web nuget-package for classic ASP.NET and activate like this (`Global.asax`)

```c#
  public class MyGlobalApplication : System.Web.HttpApplication
  {
     public static IHttpModule NLogRequestLogging = new NLog.Web.NLogRequestLoggingModule();

     public override void Init()
     {
         base.Init();
         NLogRequestLogging.Init(this);
     }
  }
```

Alternative can implement HTTP-request-logging using [Action Filters](Log-HTTP-calls).

Configure W3C Log-File with [W3CExtendedLogLayout](https://github.com/NLog/NLog/wiki/W3CExtendedLogLayout) like this in NLog.config:

```xml
<nlog throwConfigExceptions="true">
  <extensions>
    <add assembly="NLog.Web.AspNetCore"/>
  </extensions>
  <targets>
    <target type="file" name="w3c-file" filename="HttpRequests-W3C.log">
         <layout type="W3CExtendedLogLayout"/>
    </target>
  </targets>
  <rules>
     <logger name="NLogRequestLogging" minLevel="Debug" writeTo="w3c-file" final="true" />
  </rules>
</nlog>
```

Configure JSON Log-File with [JsonLayout](https://github.com/NLog/NLog/wiki/JsonLayout) like this in NLog.config:

```xml
<nlog throwConfigExceptions="true">
  <extensions>
    <add assembly="NLog.Web.AspNetCore"/>
  </extensions>
  <targets>
    <target type="file" name="http-file" filename="HttpRequests-JSON.log">
        <layout xsi:type="JsonLayout" includeAllProperties="true" maxRecursionLimit="1">
          <attribute name="timestamp" layout="${date:format=o}" />
          <attribute name="loglevel" layout="${level}" />
          <attribute name="url" layout="${aspnet-request-url}" />
          <attribute name="exception" layout="${exception:format=tostring}" />
        </layout>
    </target>
  </targets>
  <rules>
     <logger name="NLogRequestLogging" minLevel="Debug" writeTo="http-file" final="true" />
  </rules>
</nlog>
```

Note to include the HTTP Request Duration, then one can use `${aspnet-request-duration}` that outputs total milliseconds. See also [NLog.Web LayoutRenderers](https://nlog-project.org/config/?tab=layout-renderers&search=package:nlog.web)

Note to include the HTTP Posted Body, then one can use `${aspnet-request-posted-body}` together with [NLogRequestPostedBodyModule](https://github.com/NLog/NLog/wiki/AspNet-Request-posted-body-layout-renderer).