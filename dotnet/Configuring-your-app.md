**Git initial tag:** [dotnet-config-start](https://github.com/xtreme-fredrich-ombico/dotnet-rampup/tree/dotnet-config-start)

In this section, we'll configure our app so that the credentials are no longer hard-coded into the app. Recall in the previous section that the credentials to mysql are hardcoded into `Startup.cs`. However, the app is able to read configurations from `appsettings.json` and `appsettings.{EnvironmentName}.json`, as well as environment variables.

In `Startup.cs`, add a setter to the `Configuration` field. Then before the `Environment` is set, add the following:
```c#
if (!env.IsEnvironment("Integration Test"))
{
    Configuration = new ConfigurationBuilder()
        .SetBasePath(env.ContentRootPath)
        .AddJsonFile("appsettings.json")
        .AddEnvironmentVariables()
        .Build();
}
```

This setups the configuration file with `appsettings.json` as well as adds environment variables. Now replace the hard-coded credentials in `Startup.cs` with:
```c#
var hostname = $@"{Configuration["DB_HOST"]}";
var name = $@"{Configuration["DB_NAME"]}";
var username = $@"{Configuration["DB_USER"]}";
var password = $@"{Configuration["DB_PASS"]}";
opt.UseMySql($@"Server={hostname};database={name};uid={username};pwd={password};");
```

Then in the `appsettings.json` file, add the following:
```json
"DB_HOST": "localhost",
"DB_NAME": "notes",
"DB_USER": "root",
"DB_PASS": "password" 
```

Run the app and verify it still connects to your mysql instance.

Now, open a terminal and enter the following:
```
cd ~/DriderProjects/dotnet-rampup/NotesApp
DB_USER="test1234"; dotnet run
```

This will start the app but uses `DB_USER` as `test1234`. Given that the expected user is not `test1234`, the app will not be able to talk to your mysql database. Make a call to http://localhost:5000/api/notes and see the error:
```
MySql.Data.MySqlClient.MySqlException (0x80004005): Access denied for user 'test1234'@'localhost' (using password: YES)
```

The use of environment variables to overwrite `appsettings.json` will be how we'll configure our app for the cloud.

**Git tag:** [ci-build-test-start](https://github.com/xtreme-fredrich-ombico/dotnet-rampup/tree/ci-build-test-start)

**Up next:** [[CI Setup]]