**Git initial tag:** [ci-smoke-test-start](https://github.com/xtreme-fredrich-ombico/dotnet-rampup/tree/ci-smoke-test-start)

In this section, we'll add smoke tests to run against our deployed app.

### Smoke tests code

<details>
  <summary>Let's add a new project into the <b>NotesApp</b> solution called <b>NotesApp.SmokeTests</b></summary>
  <a href="https://github.com/xtreme-fredrich-ombico/dotnet-rampup/wiki/ci/ci-add-smoketests.png">
    <img src="https://github.com/xtreme-fredrich-ombico/dotnet-rampup/wiki/ci/ci-add-smoketests.png" />
  </a>
</details>

####

<details>
  <summary>Our project should now look like this:</summary>
  <a href="https://github.com/xtreme-fredrich-ombico/dotnet-rampup/wiki/ci/ci-smoke-tests-project-structure.png">
    <img src="https://github.com/xtreme-fredrich-ombico/dotnet-rampup/wiki/ci/ci-smoke-tests-project-structure.png" />
  </a>
</details>

####

Update the `NotesApp.SmokeTests.csproj` file to get `dotnet xunit` working from the command line, similar to when we added the `NotesApp.Tests` project.

Rename `UnitTest1.cs` to `SmokeTests.cs`, and update the contents:
```c#
public class SmokeTests
{
    private readonly HttpClient _httpClient;
    private readonly string _baseUrl;

    public SmokeTests()
    {
        var configuration = new ConfigurationBuilder()
            .AddJsonFile("appsettings.json")
            .AddEnvironmentVariables()
            .Build();

        _baseUrl = configuration["Endpoint"];
        _httpClient = new HttpClient();
    }

    [Fact]
    public async void GetReturnsListOfNotes()
    {
        var httpResponseMessage = await _httpClient.GetAsync(_baseUrl + "/api/notes");
        httpResponseMessage.EnsureSuccessStatusCode();
        
        var responseString = await httpResponseMessage.Content.ReadAsStringAsync();
        var note = JArray.Parse(responseString)[0];
        
        Assert.Equal(1, note["id"]);
        Assert.Equal("Note 1", note["body"]);
    }

    [Fact]
    public async void GetByIdReturnsOneNote()
    {
        var response = await _httpClient.GetAsync(_baseUrl + "/api/notes/1");
        response.EnsureSuccessStatusCode();

        var responseString = await response.Content.ReadAsStringAsync();
        var note = JObject.Parse(responseString);
        
        Assert.Equal(1, note["id"]);
        Assert.Equal("Note 1", note["body"]);
    }
}
```

In our constructor, we use the configuration to retrieve an `Endpoint` parameter as our base url from the `appsettings.json` for this project:
```json
{
  "Endpoint": "http://localhost:5000"
}
```
This will allow us to run our smoke test locally and change it at runtime for the deployed app.

In the test `GetReturnsListOfNotes`, we parse the body into an array using `JArray.Parse()` and run tests against the first item. *Recall that we initialize our db with one item.*

The test `GetByIdReturnsOneNote` does similar checks, but uses `JObject.Parse()` to parse it directly into an object.

You will also need to add the **Microsoft.AspNetCore.All** NuGet package to properly import a `ConfigurationBuilder` reference. That should get the code to compile, but running the tests will show:
```
System.IO.FileNotFoundException : The configuration file 'appsettings.json' was not found and is not optional. The physical path is '/Users/pivotal/RiderProjects/dotnet-rampup/NotesApp.SmokeTests/bin/Debug/netcoreapp2.0/appsettings.json'.
```

Recall that in `Startup.cs`, there's a line `.SetBasePath(env.ContentRootPath)` which prevents this issue at runtime. However in the test class, we don't have access to a `IHostingEnvironment` instance. Instead, go back to the `NotesApp.SmokeTests.csproj` file and add a new `<ItemGroup>`:
```xml
<ItemGroup>
    <None Include="appsettings.json" CopyToOutputDirectory="Always" />
</ItemGroup>
```
These lines copy the `appsettings.json` file into the output directory so that the test classes can find it. Run the tests again to see them passing.

### Pipeline changes

We'll update the pipeline to run these smoke tests after deploying to CF. Add a new job at the bottom of the `pipeline.yml`:
```yml
- name: smoke-test
  plan:
  - get: repo
    passed: [test]
  - get: deploy
    passed: [test]
    trigger: true
  - task: smoke-test
    file: repo/NotesApp/ci/smoke-test.yml
    params:
      Endpoint: http://notes.local.pcfdev.io
```
This job is triggered after a successful deployment and runs the `smoke-test.yml`. Note that an `Endpoint` parameter has been set. This overrides the one in our `appsettings.json`. The `smoke-test.yml` is very similar to the `test.yml`:
```yml
platform: linux

image_resource:
  type: docker-image
  source:
    repository: microsoft/dotnet

inputs:
  - name: repo

run:
  path: bash
  args:
  - -exc
  - |
    cd repo/NotesApp.SmokeTests # <-- New!
    dotnet restore
    dotnet xunit

```

Update the pipeline and push up the code.

<details>
  <summary>It should now look like this.</summary>
  <a href="https://github.com/xtreme-fredrich-ombico/dotnet-rampup/wiki/ci/ci-pipeline-smoke-test.png">
    <img src="https://github.com/xtreme-fredrich-ombico/dotnet-rampup/wiki/ci/ci-pipeline-smoke-test.png" />
  </a>
</details>

####

**Git tag:** [ci-blue-green-deployment-start](https://github.com/xtreme-fredrich-ombico/dotnet-rampup/tree/ci-blue-green-deployment-start)

**Up next:** [[Blue-Green Deployment]]