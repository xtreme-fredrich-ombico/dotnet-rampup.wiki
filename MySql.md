**Git initial tag:** [steeltoe-mysql-start](https://github.com/xtreme-fredrich-ombico/dotnet-rampup/tree/steeltoe-mysql-start)

The **MySql Service Connector** makes it easier to integrate with mysql services from the cf marketplace. Recall in `Startup.cs` how we integrate with the `p-mysql` service we setup on our cf environment:
```c#
var hostname = Configuration["vcap:services:p-mysql:0:credentials:hostname"];
var name     = Configuration["vcap:services:p-mysql:0:credentials:name"];
var username = Configuration["vcap:services:p-mysql:0:credentials:username"];
var password = Configuration["vcap:services:p-mysql:0:credentials:password"];
opt.UseMySql($@"Server={hostname};database={name};uid={username};pwd={password};");
```

There are several reasons why this is bad:
- hard-coded `vcap:services` instead of an abstraction
- hard-coded `p-mysql`, which is tied to the `p-mysql` service. Ideally we'd want to be able to change the service without changing the code
- the prefix to the hostname, username, password, and db name (which is just called `name` and is prone to misinterpretation) is generally hard to remember
- connections string `$@"Server={hostname};database={name};uid={username};pwd={password};"` is long and hard to remember

**Steeltoe** provides a **MySql Service Connector** to make this much easier.

First, add the NuGet package **Steeltoe.CloudFoundry.Connector.MySql**. This will add a `<PacakgeReference>` to your `NotesApp.csproj`:
```xml
<PackageReference Include="Steeltoe.CloudFoundry.Connector.MySql" Version="1.1.0" />
```

Next, replace the mysql setup code in `Startup.cs` with: 
```
...
if (Environment.IsEnvironment("Integration Test"))
{
    opt.UseInMemoryDatabase("notes");
}
else
{
    opt.UseMySql(Configuration); // <-- just one line!
}
...
```

**Note:** Make sure to add `using Steeltoe.CloudFoundry.Connector.MySql.EFCore;`. This step is *absolutely necessary*, and your code won't compile otherwise. The previous code, which uses the `UseMySql` method added from the **Pomelo.EntityFrameworkCore.MySql** framework. The new code uses the `UseMySql` method added by the **MySql Service Connector**.

Aside from this, we still want to be able to talk to our local mysql database. In `appsettings.json`, replace the vcap service variables with just:
```
"mysql:client:database": "notes",
"mysql:client:username": "root",
"mysql:client:password": "password"
```

The server is already `localhost` by default. The full list of options are listed below, which all require the `mysql:client` prefix:

| key                  | description                                                       |
|----------------------|-------------------------------------------------------------------|
| **server**           | Hostname or IP Address of server, defaults = localhost            |
| **port**             | Port number of server, defaults = 3306                            |
| **username**         | Username for authentication, defaults = empty                     |
| **password**         | Password for authentication, default = empty                      |
| **database**         | Schema to connect to, default = empty                             |
| **connectionString** | Full connection string, use instead of above individual settings  |
| **sslMode**          | SSL usage option, `None`, `Preferred`, `Required`, default = none |

Verify the app runs with your local mysql database and push it up to the cloud. Your smoke tests should indicate whether the integration to `p-mysql` is successful.

**Git tag:** [steeltoe-mysql-end](https://github.com/xtreme-fredrich-ombico/dotnet-rampup/tree/steeltoe-mysql-end)

**Resources**  
[Steeltoe MySql Service Connector](https://steeltoe.io/docs/steeltoe-connectors/#1-0-mysql)  