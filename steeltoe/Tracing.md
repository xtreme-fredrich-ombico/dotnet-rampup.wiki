**Git tag:** [steeltoe-mgmt-start](https://github.com/xtreme-fredrich-ombico/dotnet-rampup/tree/steeltoe-mgmt-start)  

The **Tracing** management endpoint can be used to view the last several requests made to your app.

### To add the Tracing endpoint only
- add the **Steeltoe.Management.Endpoint.Trace** NuGet package.
- in the `ConfigureServices` method of `Startup.cs`, add the tracing actuator:
    ```c#
    services.AddTraceActuator(Configuration);
    ```
- in the `Configure` method of `Startup.cs`, make use of the tracing actuator:
    ```c#
    app.UseTraceActuator();
    ```

### To add all Management endpoints
- add the **Steeltoe.Management.CloudFoundry** NuGet package.
- in the `ConfigureServices` method of `Startup.cs`, add the actuators:
    ```c#
    services.AddCloudFoundryActuators(Configuration);
    ```
- in the `Configure` method of `Startup.cs`, make use of the actuators:
    ```c#
    app.UseCloudFoundryActuators();
    ```

### To access the tracing endpoint
Go to http://localhost:5000/trace, or replace localhost with your server

The return value will look like
```
[
  {
    "timestamp": 1506618215678,
    "info": {
      "method": "GET",
      "path": "/trace",
      "headers": {
        "request": {
          "cache-control": "max-age=0",
          "connection": "keep-alive",
          "accept": "text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,image/apng,*/*;q=0.8",
          "accept-encoding": "gzip, deflate, br",
          "accept-language": "en-US,en;q=0.8",
          "cookie": "JSESSIONID=DFA77D837E932ED9E622D5A959658BB2; Idea-83e9bf59=5e84de7b-56ae-4c62-bbbe-82ec43111b32; io=b_4nzcBTpkAS5JWfAAAL",
          "host": "localhost:5000",
          "user-agent": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_12_4) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/61.0.3163.100 Safari/537.36",
          "upgrade-insecure-requests": "1"
        },
        "response": {
          "date": "Thu, 28 Sep 2017 21:03:35 GMT",
          "transfer-encoding": "chunked",
          "content-type": "application/vnd.spring-boot.actuator.v1+json",
          "server": "Kestrel",
          "status": "200"
        }
      },
      "timeTaken": "96"
    }
  },
  ...
]
```

Various settings can be configured in `appsettings.json`. For all the keys, click [here](https://steeltoe.io/docs/steeltoe-management/#1-2-6-1-settings).

**Git tag, only health endpoint:** [steeltoe-tracing-only-end](https://github.com/xtreme-fredrich-ombico/dotnet-rampup/tree/steeltoe-tracing-only-end)  
**Git tag, all endpoints:** [steeltoe-tracing-all-end](https://github.com/xtreme-fredrich-ombico/dotnet-rampup/tree/steeltoe-tracing-all-end)

**Resources**  
[Steeltoe Management - Tracing](https://steeltoe.io/docs/steeltoe-management/#1-2-6-tracing)  