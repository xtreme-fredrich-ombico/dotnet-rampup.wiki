**Git initial tag:** dotnet-in-memory-db-start

### Setting up the NotesService
In this section, we'll make use of an in-memory database to store our notes. 

First, add a `NoteContext` class in the `Models` folder:

``` c#
public class NoteContext : DbContext
{
    public NoteContext(DbContextOptions<NoteContext> options)
        : base(options)
    {
    }

    public DbSet<Note> NotesSet { get; set; }
}
```

This class extends a `DbContext` which represents a session with the Db. The `DbSet` is used to query and save `Note` objects into the database.

Then in the `Startup.cs` class, add the following above `services.AddMvc();`: 

```c#
services.AddDbContext<NoteContext>(opt =>
{
    opt.UseInMemoryDatabase();
});
```
This will add our `NoteContext` class to be usable for dependency injection. The `opt` configures it as an in-memory database. 

Now, we'll not use it directly in the controller as that is beyond its scope. Instead, we'll add a service to abstract it out. Create a new `Services` directory and add a `NoteService` class:
```c#
public NoteService(NoteContext context)
{

}
```

 Also add the same directory in the test project and create a `NoteServiceTest` class:
```c#
public class NoteServiceTest
{
    private readonly DbContextOptions<NoteContext> _dbContextOptions;

    public NoteServiceTest()
    {
        _dbContextOptions = new DbContextOptionsBuilder<NoteContext>()
            .UseInMemoryDatabase(databaseName: Guid.NewGuid().ToString())
            .Options;
    }
    
    [Fact]
    public void SavesNote()
    {
        Note note;
        using (var context = new NoteContext(_dbContextOptions))
        {
            var service = new NoteService(context);
            note = service.Add("note 1");
        }
        Assert.Equal("note 1", note.Body);
    }

    [Fact]
    public void GetsListOfNotes()
    {
        List<Note> notes;
        using (var context = new NoteContext(_dbContextOptions))
        {
            var service = new NoteService(context);
            service.Add("note 1");
            service.Add("note 2");

            notes = service.GetNotes();
        }
            
        Assert.Equal(2, notes.Count);
        Assert.Equal("note 1", notes.ElementAt(0).Body);
        Assert.Equal("note 2", notes.ElementAt(1).Body);
    }

    [Fact]
    public void GetsNoteById()
    {
        Note note;
        using (var context = new NoteContext(_dbContextOptions))
        {
            var service = new NoteService(context);
            var item = service.Add("note 1");

            note = service.GetById(item.Id);
        }
        
        Assert.Equal("note 1", note.Body);
    }
}
```

Add the missing methods, `Add`, `GetNotes`, and `GetById`, into `NoteService`. This suite of tests check adding, getting a list of notes, and getting a note by id. Run the tests to see them fail.

Now add the implementations to make the test pass:
```c#
public class NoteService
{
    private readonly NoteContext _context;

    public NoteService(NoteContext context)
    {
        _context = context;
    }

    public Note Add(string note)
    {
        EntityEntry<Note> entityEntry = _context.Add(new Note() { Body = note});
        _context.SaveChanges();
        return entityEntry.Entity;
    }

    public List<Note> GetNotes()
    {
        return _context.NotesSet.ToList();
    }

    public Note GetById(long id)
    {
        return _context.NotesSet.FirstOrDefault(t => t.Id == id);
    }
}
```

As you can see the `NotesSet` in the `DbContext` is used to add and query the notes from the db.

**Update and Delete implementations have been skipped for this tutorial.**

### Using the NoteService

To utilize the `NoteService` in our controller, we'll first have to first make it available for dependency injection. In `Startup.cs`, add the following line after adding the db context:
```c#
services.AddTransient(typeof(NoteService));
```
For more info about `AddTransient`, see this link on [Service Lifetimes and Registration Options](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/dependency-injection#service-lifetimes-and-registration-options).

Let's add a couple more tests:

``` c#
[Fact]
public async void GetByIdReturnsNote()
{
    var response = await _client.GetAsync("/api/notes/1");
    response.EnsureSuccessStatusCode();

    var responseString = await response.Content.ReadAsStringAsync();
    
    var note = JsonConvert.DeserializeObject<Note>(responseString);
    Assert.Equal(1, note.Id);
    Assert.Equal("Note 1", note.Body);
}

[Fact]
public async void CreateAddsNote()
{
    var requestBody = JsonConvert.SerializeObject(new Note() {Body = "Write code"});
    var httpContent = new StringContent(requestBody, Encoding.UTF8, "application/json");

    var response = await _client.PostAsync("/api/notes", httpContent);
    response.EnsureSuccessStatusCode();
    
    var url = response.Headers.Location;
    var todoItemResponse = await _client.GetAsync(url);
    var responseString = await todoItemResponse.Content.ReadAsStringAsync();
    
    var note = JsonConvert.DeserializeObject<Note>(responseString);
    
    Assert.Equal("Write code", note.Body);
    Assert.Equal(2, note.Id);
}
```

The first test checks the `GET /api/notes/{id}` endpoint, while the second test checks the `POST /api/notes` endpoint. The latter also makes use of the location header field returned in the `POST` call to get the newly created note. Run the tests and see these two fail.




**References**  
[Configuring DbContext](https://docs.microsoft.com/en-us/ef/core/miscellaneous/configuring-dbcontext)  
[Service Lifetimes and Registration Options](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/dependency-injection#service-lifetimes-and-registration-options)  
[HTTP Location](https://en.wikipedia.org/wiki/HTTP_location)  