**Git initial tag:** `dotnet-rest-api-start`

In this section, we'll build a RESTful endpoint for our project. When the new project was created, an auto-generated `ValuesController` class was created. Start by taking a look at the class. The class has an attribute `Route` with the parameter `api/[controller]`. (Attributes are similar to Java's annotations) This routes requests for `/api/values` this class. 

There are also methods attributed with `HttpGet`, `HttpPost`, `HttpPut`, and `HttpDelete` indicating the basic crud operations for the api. Try running the app and opening http://localhost:5000/api/values to verify it returns `["value1", "value2"]`.

Let's first rename this class to `NotesController` as we are making a notes app. Also update the comments to replace `value` with `notes`, since the endpoint will now be `/api/notes`.

Now we'll start writing tests for our api. We'll add the tests in a separate project called `NotesApp.Tests`. With a separate project, it will be easier to run unit tests separately from smoke tests. Right-click the `NotesApp` project and select **New Project**. 

<details>
  <summary>Select <b>xUnit Test project</b> under the <b>.NET Core</b> section</summary>
  <a href="https://github.com/xtreme-fredrich-ombico/dotnet-rampup/wiki/dotnet/dotnet-restapi-new-tests-project.png">
    <img src="https://github.com/xtreme-fredrich-ombico/dotnet-rampup/wiki/dotnet/dotnet-restapi-new-tests-project.png" />
  </a>
</details>

