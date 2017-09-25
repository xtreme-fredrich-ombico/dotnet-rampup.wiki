**Git initial tag:** `dotnet-mysql-start`

In this section we'll integrate mySql with the app. 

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

