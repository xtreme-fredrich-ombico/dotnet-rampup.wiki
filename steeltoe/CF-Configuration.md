**Git initial tag:** [steeltoe-config-start](https://github.com/xtreme-fredrich-ombico/dotnet-rampup/tree/steeltoe-config-start)

One of the tools **Steeltoe** provides is the **Steeltoe.Extensions.Configuration.CloudFoundry** package, which we used in [[Connect to a DB on CF]]. This package makes the Cloud Foundry environment variables `VCAP_APPLICATION`, `VCAP_SERVICES` and `CF_*` accessible to our .NET app.

- `VCAP_SERVICES` - provides external services (DB, Caches, etc)
- `VCAP_APPLICATION` - provides info about our instances (url, memory and disk limits, etc)
- `CF_*` - e.g. `CF_INSTANCE_GUID`, `CF_INSTANCE_ADDR`, and `CF_INSTANCE_INDEX` provide instance-specific details

We added the **Steeltoe.Extensions.Configuration.CloudFoundry** package via **NuGet**, which updates the `NotesApp.csproj` file with a new `<PackageReference>` entry:
```xml
<PackageReference Include="Steeltoe.Extensions.Configuration.CloudFoundry" Version="1.1.1" />
```

As part of our `Configuration` setup in `Startup.cs`, we called `.AddCloudFoundry()` on the `ConfigurationBuilder`:
```c#
Configuration = new ConfigurationBuilder()
                .SetBasePath(env.ContentRootPath)
                .AddJsonFile("appsettings.json")
                .AddEnvironmentVariables()
                .AddCloudFoundry() // <--
                .Build();
```

This allows us to reference the `VCAP_SERVICES`:
```c#
var hostname = Configuration["vcap:services:p-mysql:0:credentials:hostname"];
var name     = Configuration["vcap:services:p-mysql:0:credentials:name"];
...
```

### Referencing the configuration from outside Startup.cs

The `VCAP_SERVICES` and `VCAP_APPLICATION` can be referenced outside the `Startup` class by adding it to the dependency injection framework in `ConfigureServices()`:
```c#
public class Startup
{
    public Startup(IConfiguration configuration, IHostingEnvironment env)
    {
        Configuration = configuration;
        if (!env.IsEnvironment("Integration Test"))
        {
            Configuration = new ConfigurationBuilder()
                .SetBasePath(env.ContentRootPath)
                .AddJsonFile("appsettings.json")
                .AddEnvironmentVariables()
                .AddCloudFoundry()
                .Build();
        }

        Environment = env;
    }

    public IConfiguration Configuration { get; set; }
    public IHostingEnvironment Environment { get; set; }

    // This method gets called by the runtime. Use this method to add services to the container.
    public void ConfigureServices(IServiceCollection services)
    {
        services.AddDbContext<NoteContext>(opt =>
        {
            if (Environment.IsEnvironment("Integration Test"))
            {
                opt.UseInMemoryDatabase("notes");
            }
            else
            {
                var hostname = Configuration["vcap:services:p-mysql:0:credentials:hostname"];
                var name     = Configuration["vcap:services:p-mysql:0:credentials:name"];
                var username = Configuration["vcap:services:p-mysql:0:credentials:username"];
                var password = Configuration["vcap:services:p-mysql:0:credentials:password"];
                opt.UseMySql($@"Server={hostname};database={name};uid={username};pwd={password};");
            }
        });

        services.AddTransient(typeof(NoteService));

        services.AddOptions(); //<!-- new!

        services.Configure<CloudFoundryApplicationOptions>(Configuration); // <-- VCAP_APPLICATION
        services.Configure<CloudFoundryServicesOptions>(Configuration);  // <-- VCAP_SERVICES

        services.AddMvc();
    }

    // This method gets called by the runtime. Use this method to configure the HTTP request pipeline.
    public void Configure(IApplicationBuilder app, IHostingEnvironment env)
    {
        if (env.IsDevelopment())
        {
            app.UseDeveloperExceptionPage();
        }

        app.UseMvc();
    }
}
```

*Note that the `Configuration` initialization has been moved to the constructor and the class has been cleaned up.*

Make an `InfoController.cs` class where we'll expose some of the environment variables for illustrative purposes:
```c#
[Route("api/[controller]")]
public class InfoController : Controller
{
    public InfoController(
        IOptions<CloudFoundryApplicationOptions> appOptions,
        IOptions<CloudFoundryServicesOptions> serviceOptions)
    {
        AppOptions = appOptions.Value;
        ServiceOptions = serviceOptions.Value;
    }

    private CloudFoundryServicesOptions ServiceOptions { get; }
    private CloudFoundryApplicationOptions AppOptions { get; }

    public IActionResult Index()
    {
        return Json(new {
            applicationName = AppOptions.ApplicationName,
            hostname = ServiceOptions.Services
                .SingleOrDefault(s => "notes-db".Equals(s.Name))?
                .Credentials["hostname"]
                .Value
        });
    }
}
```

We've made a `/api/info` endpoint that displays returns the `VCAP_APPLICATION.application_name` and `VCAP_SERVICES.p-mysql.[0].credentials.hostname` fields. This won't work locally, but when deployed the response would look like:
```
{
    "applicationName": "notes",
    "hostname": "mysql-broker.local.pcfdev.io"
}
```

**Git tag:** [steeltoe-config-end](https://github.com/xtreme-fredrich-ombico/dotnet-rampup/tree/steeltoe-config-end)

**Up next:** [[Service Connectors]]

**References**  
[Cloud Foundry Environment Variables](https://docs.run.pivotal.io/devguide/deploy-apps/environment-variable.html)  
[Steeltoe Configuration](https://steeltoe.io/docs/steeltoe-configuration/)  