**Git tag:** [steeltoe-mgmt-start](https://github.com/xtreme-fredrich-ombico/dotnet-rampup/tree/steeltoe-mgmt-start)  

The **Info** management endpoint can be used to expose info about your app. 

### To add the Health endpoint only
- add the **Steeltoe.Management.Endpoint.Info** NuGet package.
- in the `ConfigureServices` method of `Startup.cs`, add the info actuator:
    ```c#
    services.AddInfoActuator(Configuration);
    ```
- in the `Configure` method of `Startup.cs`, make use of the info actuator:
    ```c#
    app.UseInfoActuator();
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

### To access the info endpoint
Go to http://localhost:5000/info, or replace localhost with your server

The return value will look like:
```
{}
```

### Exposing AppSettings
By default, the info endpoint exposes values in your configuration that have an `info` prefix. For example, add to the `appsettings.json`:
```
"info:testKey" : "testValue"
```
and re-run the app to see:
```
{
  "testKey": "testValue"
}
```

### Extending the Info endpoint
The info endpoint can be customized to return additional data.

Create a `CustomInfoContributor` class:
```c#
public class CustomInfoContributor : IInfoContributor
{
    public void Contribute(IInfoBuilder builder)
    {
        Dictionary<string, object> result = new Dictionary<string, object>();
        result.Add("time", DateTime.Now);
        builder.WithInfo(result);
    }
}
```

Add `CustomInfoContributor` as a singleton to the dependency injection framework in `ConfigureServices` of `Startup.cs`:
```c#
services.AddSingleton<IInfoContributor, CustomInfoContributor>();
```

Re-run and observe the response:
```
{
  "testKey": "testValue",
  "time": "2017-09-28T16:00:54.64204-04:00"
}

```
**Git tag, only info endpoint:** [steeltoe-info-only-end](https://github.com/xtreme-fredrich-ombico/dotnet-rampup/tree/steeltoe-info-only-end)  

**Git tag, all endpoints:** [steeltoe-info-all-end](https://github.com/xtreme-fredrich-ombico/dotnet-rampup/tree/steeltoe-info-all-end)  

**Resources**  
[Steeltoe Mangement - Info](https://steeltoe.io/docs/steeltoe-management/#1-2-4-info)