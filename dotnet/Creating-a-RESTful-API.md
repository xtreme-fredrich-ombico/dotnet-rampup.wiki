**Git initial tag:** `dotnet-rest-api-start`

In this section, we'll build a RESTful endpoint for our project. When the new project was created, an auto-generated `ValuesController` class was created. Start by taking a look at the class. The class has an attribute `Route` with the parameter `api/[controller]`. (Attributes are similar to Java's annotations) This routes requests for `/api/values` this class. 

There are also methods attributed with `HttpGet`, `HttpPost`, `HttpPut`, and `HttpDelete` indicating the basic crud operations for the api. Try running the app and opening http://localhost:5000/api/values to verify it returns `["value1", "value2"]`.

Let's first rename this class to `NotesController` as we are making a notes app. Also update the comments to replace `value` with `notes`, since the endpoint will now be `/api/notes`.
