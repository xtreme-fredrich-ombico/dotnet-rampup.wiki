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

You should see something like:
```
Build started, please wait...
Build completed.

Test run for /Users/pivotal/workspace/dotnet-rampup/NotesApp.Tests/bin/Debug/netcoreapp2.0/NotesApp.Tests.dll(.NETCoreApp,Version=v2.0)
Microsoft (R) Test Execution Command Line Tool Version 15.3.0-preview-20170628-02
Copyright (c) Microsoft Corporation.  All rights reserved.

Starting test execution, please wait...
[xUnit.net 00:00:00.3932200]   Discovering: NotesApp.Tests
[xUnit.net 00:00:00.4672170]   Discovered:  NotesApp.Tests
[xUnit.net 00:00:00.4757700]   Starting:    NotesApp.Tests
[xUnit.net 00:00:00.6048070]   Finished:    NotesApp.Tests

Total tests: 1. Passed: 1. Failed: 0. Skipped: 0.
Test Run Successful.
Test execution time: 1.3465 Seconds
```

With this, we'll be able to run tests from the command line in our CI environment.

**Having Problems?**

On some versions of xunit you may receive this error when using `dotnet test`:
```
No test is available in /Users/<user>/RiderProjects/dotnet-rampup/NotesApp.Tests/bin/Debug/netcoreapp2.0/NotesApp.Tests.dll. 
Make sure that test discoverer & executors are registered and platform & framework version settings are appropriate and try again.
```

If this happens you may want to update your xunit and xunit.runner.visualstudio dependencies like this in the NoteApp.Tests.csproj:
```
  <PackageReference Include="xunit" Version="2.3.0-beta4-build3742" />
  <PackageReference Include="xunit.runner.visualstudio" Version="2.3.0-beta4-build3742" />
```

**Git tag:** [dotnet-rest-api-start](https://github.com/xtreme-fredrich-ombico/dotnet-rampup/tree/dotnet-rest-api-start)

**Up Next:** [[Creating a RESTful API]]

**References**  
[Getting started with xUnit.net (.NET Core / ASP.NET Core)](https://xunit.github.io/docs/getting-started-dotnet-core)