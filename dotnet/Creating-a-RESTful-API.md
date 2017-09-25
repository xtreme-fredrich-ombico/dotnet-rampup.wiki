**Git initial tag:** `dotnet-rest-api-start`

In this section, we'll build a RESTful endpoint for our project. When the new project was created, an auto-generated `ValuesController` class was created. Start by taking a look at the class. The class has an attribute `Route` with the parameter `api/[controller]`. (Attributes are similar to Java's annotations) This routes requests for `/api/values` this class. 

There are also methods attributed with `HttpGet`, `HttpPost`, `HttpPut`, and `HttpDelete` indicating the basic crud operations for the api. Try running the app and opening http://localhost:5000/api/values to verify it returns `["value1", "value2"]`.

Let's first rename this class to `NotesController` as we are making a notes app. Also update the comments to replace `value` with `notes`, since the endpoint will now be `/api/notes`.

In the `NotesApp.Tests` project, add a `Controllers` directory to mirror the main project. In the `Controllers` directory, add our test class `NotesControllerTest`. Since we're testing an endpoint, we're going to need to simulate a test server. After all, we don't want to require a running server for our unit tests.

We're going to make use of the `TestServer` class, a part of the **Microsoft.AspNetCore.TestHost** framework. This is not part of the original **Microsoft.NET.Test.Sdk** framework that comes from the auto-generated package. As such, we'll need to add it as a dependency.

Dependencies in .NET are hosted on [NuGet](https://www.nuget.org/) (The .NET equivalent to MavenCentral, JCenter, npm, etc). The IDE has a built in NuGet browser where you can search and add NuGet packages to the project. Navigate to **View -> Tool Windows -> NuGet**. It also appears on the bottom of your screen in between **TODO** and **Unit Tests**

<details>
  <summary>Open it and search for <b>Microsoft.AspNetCore.TestHost</b> and add it to the <b>NotesApp.Tests</b> project. </summary>
  <a href="https://github.com/xtreme-fredrich-ombico/dotnet-rampup/wiki/dotnet/dotnet-restapi-nuget-testhost.png">
    <img src="https://github.com/xtreme-fredrich-ombico/dotnet-rampup/wiki/dotnet/dotnet-restapi-nuget-testhost.png" />
  </a>
</details>

####


<details>
  <summary>While you're there also add Moq, a mocking framework, to the <b>NotesApp.Tests</b> project.</summary>
  <a href="https://github.com/xtreme-fredrich-ombico/dotnet-rampup/wiki/dotnet/dotnet-restapi-nuget-moq.png">
    <img src="https://github.com/xtreme-fredrich-ombico/dotnet-rampup/wiki/dotnet/dotnet-restapi-nuget-moq.png" />
  </a>
</details>

####

Add a `TestServer` and and `HttpClient` as fields:
```c#
private TestServer _server;
private HttpClient _client;

public NotesControllerTest()
{
    _server = new TestServer(new WebHostBuilder()
        .UseStartup<Startup>());
    _client = _server.CreateClient();
}
```

The `Startup` class comes from the main project, and is shown as an error as the test project does not have a reference to the main project. 

Resolve this by adding the reference to the project.