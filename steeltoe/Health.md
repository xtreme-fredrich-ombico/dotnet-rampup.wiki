**Git tag:** [steeltoe-mgmt-start](https://github.com/xtreme-fredrich-ombico/dotnet-rampup/tree/steeltoe-mgmt-start)  

The **Health** management endpoint can be used to check the health of your app. 

### To add the Health endpoint only
- add the **Steeltoe.Management.Endpoint.Health** NuGet package.
- in the `ConfigureServices` method of `Startup.cs`, add the health actuator:
    ```c#
    services.AddHealthActuator(Configuration);
    ```
- in the `Configure` method of `Startup.cs`, make use of the health actuator:
    ```c#
    app.UseHealthActuator();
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

### To access the health endpoint
Go to http://localhost:5000/health, or replace localhost with your server

The return value will look like:
```json
{
  "diskSpace": {
    "free": 54181650432,
    "status": "UP",
    "threshold": 10485760,
    "total": 249779191808
  },
  "status": "UP"
}
```

### To customize the health endpoint
The health endpoint can be customized to return additional data.

Create a `CustomHealthContributor` class:
```c#
public class CustomHealthContributor: IHealthContributor
{
    public Health Health()
    {
        Health health = new Health();

        health.Details.Add("time", DateTime.Now);
        health.Status = HealthStatus.UP;
        
        return health;
    }

    public string Id { get; } = "serverDetails";
}
```

Add `CustomHealthContributor` as a singleton to the dependency injection framework in `ConfigureServices` of `Startup.cs`:
```c#
services.AddSingleton<IHealthContributor, CustomHealthContributor>();
```

Re-run and observe the response:
```json
{
  "diskSpace": {
    "free": 54158221312,
    "status": "UP",
    "threshold": 10485760,
    "total": 249779191808
  },
  "serverDetails": {
    "time": "2017-09-28T14:44:11.843755-04:00"
  },
  "status": "UP"
}
```
A `Server Details` key has been added as specified by the `Id` field of `CustomHealthContributor`. It has a `time` field, as per `health.Details.Add`. You could modify this to test the SQL server or other connected endpoints.

**Git tag, only health endpoint:** [steeltoe-health-only-end](https://github.com/xtreme-fredrich-ombico/dotnet-rampup/tree/steeltoe-health-only-end)  
**Git tag, all endpoints:** [steeltoe-health-all-end](https://github.com/xtreme-fredrich-ombico/dotnet-rampup/tree/steeltoe-health-all-end)

**Resources**  
[Steeltoe Management - Health](https://steeltoe.io/docs/steeltoe-management/#1-2-3-health)  