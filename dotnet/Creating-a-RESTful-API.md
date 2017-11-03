**Git initial tag:** [dotnet-rest-api-start](https://github.com/xtreme-fredrich-ombico/dotnet-rampup/tree/dotnet-rest-api-start)

In this section, we'll build a RESTful endpoint for our project. When the new project was created, an auto-generated `ValuesController` class was created. Start by taking a look at the class. The class has an attribute `Route` with the parameter `api/[controller]`. (Attributes are similar to Java's annotations) This routes requests for `/api/values` this class. 

There are also methods attributed with `HttpGet`, `HttpPost`, `HttpPut`, and `HttpDelete` indicating the basic crud operations for the api. Try running the app and opening http://localhost:5000/api/values to verify it returns `["value1", "value2"]`.

Let's first rename this class to `NotesController` as we are making a notes app. Also update the comments to replace `value` with `notes`, since the endpoint will now be `/api/notes`.

In the `NotesApp.Tests` project, add a `Controllers` directory to mirror the main project. In the `Controllers` directory, add our test class `NotesControllerTest`. Since we're testing an endpoint, we're going to need to simulate a test server. After all, we don't want to require a running server for our unit tests.

We're going to make use of the `TestServer` class, a part of the **Microsoft.AspNetCore.TestHost** framework. This is not part of the original **Microsoft.NET.Test.Sdk** framework that comes from the auto-generated package. As such, we'll need to add it as a dependency.

Dependencies in .NET are hosted on [NuGet](https://www.nuget.org/) (The .NET equivalent to MavenCentral, JCenter, npm, etc). The IDE has a built in NuGet browser where you can search and add NuGet packages to the project. Navigate to **View -> Tool Windows -> NuGet**. Alternatively, you can **right-click** on a project or solution and click **Manage NuGet Packages**. It also appears on the bottom of your screen in between **TODO** and **Unit Tests**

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

These changes are reflected as new `<PackageReference>` entries in the `NotesApp.Tests.csproj`.

In the **NotesApp** project, create a `Models` folder and add a `Note` class, which looks as follows:
```c#
public class Note
{
    public long Id { get; set; }
    public string Body { get; set; }
}
```
We've got two fields, an `Id` for a unique id, and `Body` for the contents.

Now let's start writing some tests. In the `NotesControllerTests` class, initialize a `TestServer` and `HttpClient` as follows:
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

####

<details>
  <summary>Resolve this by adding the reference to the project.</summary>
  <a href="https://github.com/xtreme-fredrich-ombico/dotnet-rampup/wiki/dotnet/dotnet-restapi-reference-project.png">
    <img src="https://github.com/xtreme-fredrich-ombico/dotnet-rampup/wiki/dotnet/dotnet-restapi-reference-project.png" />
  </a>
</details>

####

The constructor is used as a setup method which executes before each tests. It is the equivalent of `@Before` in junit 4 or `@BeforeEach` in junit 5.

Let's add a test to get a list of notes. We'll build our api to always have at least one note returned by default.

```c#
[Fact]
public async void GetAllReturnsList()
{
    var response = await _client.GetAsync("/api/notes");
    response.EnsureSuccessStatusCode();

    var responseString = await response.Content.ReadAsStringAsync();
    
    var notes = JsonConvert.DeserializeObject<Note[]>(responseString);
    Assert.Equal(1, notes.Length);
    Assert.Equal(1, notes[0].Id);
    Assert.Equal("Note 1", notes[0].Body);
}
```

Let's take a look at the test. We've got a `[Fact]` attribute, to denote this method as a test, similar to `@Test` in junit. We make an api call to `/api/notes`, and ensure the response is successful (HTTP code 2xx). The body is read and deserialized into an array of `Note` objects. The array length is checked, as well as the id and body of the first item in the array.

Now, let's get the test to pass. In the `NotesController`, update the `Get()` method as follows:
``` c#
[HttpGet]
public IEnumerable<Note> Get()
{
    return new Note[] { new Note() { Id = 1, Body = "Note 1"} };
}
```

Run the test again and it should pass.

If you run the main app and open http://localhost:5000/api/notes in your browser, you should see 
```json
[
    {
        "id": 1,
        "body": "Note 1"
    }
]
```

Before we go into more tests and endpoints, it's a good idea at this point to start using a database. We'll integrate an in-memory database in the next section.

**Git tag:** [dotnet-in-memory-db-start](https://github.com/xtreme-fredrich-ombico/dotnet-rampup/tree/dotnet-in-memory-db-start)

**Up next:** [[Adding an in-memory db]]

**References**  
[Comparing xUnit.net to other frameworks](https://xunit.github.io/docs/comparisons.html#assertions)  