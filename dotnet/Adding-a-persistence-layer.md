**Git initial tag:** [dotnet-mysql-start](https://github.com/xtreme-fredrich-ombico/dotnet-rampup/tree/dotnet-mysql-start)

In this section we'll integrate mysql with the app. 

Install and start `mysql` onto your local machine:
```
brew install mysql
brew services start mysql
```

For our project, we'll be using [Pomelo.EntityFrameworkCore.MySql](https://github.com/PomeloFoundation/Pomelo.EntityFrameworkCore.MySql) to integrate with a mysql db.

<details>
  <summary>Add the <b>Pomelo.EntityFrameworkCore.MySql</b> from NuGet to <b>NotesApp</b> project.</summary>
  <a href="https://github.com/xtreme-fredrich-ombico/dotnet-rampup/wiki/dotnet/dotnet-mysq-pomelo-nuget.png">
    <img src="https://github.com/xtreme-fredrich-ombico/dotnet-rampup/wiki/dotnet/dotnet-mysq-pomelo-nuget.png" />
  </a>
</details>

####

In `Startup.cs`, replace usage of the in-memory database with the code below:
``` c#
services.AddDbContext<NoteContext>(opt =>
{
    // opt.UseInMemoryDatabase();
    var hostname = "localhost";
    var name = "notes";
    var username = "root";
    var password = "password";
    opt.UseMySql($@"Server={hostname};database={name};uid={username};pwd={password};");
});
```

Replace username and password with your credentials. Run the app, and make an api call to http://localhost:5000/api/notes. You should see the default note added:
```json
[
    {
        "id": 1,
        "body": "Note 1"
    }
]
```

In a terminal, launch into mysql and explore the table:
```
mysql> use notes;
Database changed

mysql> show tables;
+-----------------+
| Tables_in_notes |
+-----------------+
| NotesSet        |
+-----------------+
1 row in set (0.00 sec)

mysql> select * from NotesSet;
+----+--------+
| Id | Body   |
+----+--------+
|  1 | Note 1 |
+----+--------+
1 row in set (0.00 sec)
```

As you can see, a database and table has automatically been added.

Run the tests a couple of times. Note that tests in `NotesControllerTest` start failing. Since it is also using the real database, the tests that add entries utilize the mysql database. We'd like to have mysql, but we also need the controller tests to pass. As such, we'll need to make use of environments such that controller tests utilize the in-memory db while mysql is used at runtime.

In the `NotesControllerTest` class, we'll update the `_server` setup to use a different environment:
```c#
_server = new TestServer(new WebHostBuilder()
            .UseEnvironment("Integration Test")
            .UseStartup<Startup>());
```
The environment chosen is `Integration Test`. 

Update the `Startup` class as follows:
``` c#
public class Startup
{
    public Startup(IConfiguration configuration)
    {
        Configuration = configuration;
    }

    public IConfiguration Configuration { get; }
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
                var hostname = "localhost";
                var name = "notes";
                var username = "root";
                var password = "password";
                opt.UseMySql($@"Server={hostname};database={name};uid={username};pwd={password};");    
            }
        });

        services.AddTransient(typeof(NoteService));

        services.AddMvc();
    }

    // This method gets called by the runtime. Use this method to configure the HTTP request pipeline.
    public void Configure(IApplicationBuilder app, IHostingEnvironment env)
    {
        if (env.IsDevelopment())
        {
            app.UseDeveloperExceptionPage();
        }

        Environment = env;
        app.UseMvc();
    }
}
```

A `Environment` field now exists. It is populated in the `Configure()` and utilized when the db context is added. By using `UseInMemoryDatabase` only when the environment is `Integration Test` we'll be able to use mysql in all other cases. Run the tests again and verify they pass.

This works for now, but we'd rather not hardcode these parameters in. That would make it difficult to change at runtime. Fortunately there's a way around this. Let's take a look at configuration next.

**Git tag:** [dotnet-config-start](https://github.com/xtreme-fredrich-ombico/dotnet-rampup/tree/dotnet-config-start)

**Up next:** [[Configuring your app]]