**Git initial tag:** `dotnet-mysql-start`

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
```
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

Run the tests a couple of times. Note that tests in `NotesControllerTest` start failing. Since it is also using the real database, the tests that add entries utilize the mysql database. We'd like to have mysql, but we also need the Controller tests to pass. As such, we'll need to make use of environments such that controller tests utilize the in-memory db while mysql is used at runtime.