**Git tag:** [dotnet-xunit-setup-start](https://github.com/xtreme-fredrich-ombico/dotnet-rampup/tree/dotnet-xunit-setup-start)

In this section, we'll be setting up our project to add tests and to be able to run tests from the command line.

We'll be adding tests in a separate project called `NotesApp.Tests`. With a separate project, it will be easier to run unit tests separately from smoke tests. Right-click the `NotesApp` project and select **New Project**. 

<details>
  <summary>Select <b>xUnit Test project</b> under the <b>.NET Core</b> section</summary>
  <a href="https://github.com/xtreme-fredrich-ombico/dotnet-rampup/wiki/dotnet/dotnet-xunit-setup-new-tests-project.png">
    <img src="https://github.com/xtreme-fredrich-ombico/dotnet-rampup/wiki/dotnet/dotnet-xunit-setup-new-tests-project.png" />
  </a>
</details>

####

<details>
  <summary>Your project should now look like this:</summary>
  <a href="https://github.com/xtreme-fredrich-ombico/dotnet-rampup/wiki/dotnet/dotnet-xunit-setup-project-structure.png">
    <img src="https://github.com/xtreme-fredrich-ombico/dotnet-rampup/wiki/dotnet/dotnet-xunit-setup-project-structure.png" />
  </a>
</details>

####

In the `UnitTest1.cs` class, let's add a simple test to see the test framework running.
```c#
[Fact]
public void Test1()
{
    Assert.True(true);
}
```

Run the test by right clicking on NotesApp.Tests and click "Run Unit Tests". Verify that it succeeds.

Now let's try it from the command line. This is important since we won't be using the IDE to run the tests when we're in the ci environment. 

```
cd ~/RiderProjects/dotnet-rampup/NotesApp.Tests
dotnet test
```

You should see an error:
```
No test is available in /Users/<user>/RiderProjects/dotnet-rampup/NotesApp.Tests/bin/Debug/netcoreapp2.0/NotesApp.Tests.dll. 
Make sure that test discoverer & executors are registered and platform & framework version settings are appropriate and try again.
```

There's some work to be done to get xUnit, the test framework, working with .NET Core 2.0 from the command line.

First go back to the IDE and open the `NotesApp.Tests.csproj` file. In the `<ItemGroup>` section, update the `Version` for `xunit` and `xunit.runner.visualstudio` to `2.3.0-beta4-build3742`. Also add this in the same section:
```xml
<DotNetCliToolReference Include="dotnet-xunit" Version="2.3.0-beta4-build3742" />
```

Your `ItemGroup` should look something like:
```xml
<ItemGroup>
    <PackageReference Include="Microsoft.NET.Test.Sdk" Version="15.3.0-preview-20170628-02" />
    <PackageReference Include="xunit" Version="2.3.0-beta4-build3742" />
    <PackageReference Include="xunit.runner.visualstudio" Version="2.3.0-beta4-build3742" />
    <DotNetCliToolReference Include="dotnet-xunit" Version="2.3.0-beta4-build3742" />
</ItemGroup>
```

This changes the dependency versions we're using and adds a cli tool to `dotnet`. Run the test from the IDE to verify it still passes. Then in the command line, run:
```
dotnet xunit
```

You should see something like:
```
Detecting target frameworks in NotesApp.Tests.csproj...
Building for framework netcoreapp2.0...
  NotesApp.Tests -> /Users/pivotal/RiderProjects/dotnet-rampup/NotesApp.Tests/bin/Debug/netcoreapp2.0/NotesApp.Tests.dll
Running .NET Core tests for framework netcoreapp2.0...
xUnit.net Console Runner (64-bit .NET Core 4.6.00001.0)
  Discovering: NotesApp.Tests
  Discovered:  NotesApp.Tests
  Starting:    NotesApp.Tests
  Finished:    NotesApp.Tests
=== TEST EXECUTION SUMMARY ===
   NotesApp.Tests  Total: 1, Errors: 0, Failed: 0, Skipped: 0, Time: 0.131s
```

With this, we'll be able to run tests from the command line in our CI environment.

**Git tag:** [dotnet-rest-api-start](https://github.com/xtreme-fredrich-ombico/dotnet-rampup/tree/dotnet-rest-api-start)

**Up Next:** [[Creating a RESTful API]]

**References**  
[Getting started with xUnit.net (.NET Core / ASP.NET Core)](https://xunit.github.io/docs/getting-started-dotnet-core)