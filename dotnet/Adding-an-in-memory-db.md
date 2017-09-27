**Git initial tag:** [dotnet-in-memory-db-start](https://github.com/xtreme-fredrich-ombico/dotnet-rampup/tree/dotnet-in-memory-db-start)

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
            .UseInMemoryDatabase()
            .Options;
    }
    
    [Fact]
    public void SavesNote()
    {
        Note note;
        using (var context = new NoteContext(_dbContextOptions))
        {
            var service = new NoteService(context);
            note = service.Add(new Note() { Body = "Note"});
        }
        Assert.Equal("Note", note.Body);
    }

    [Fact]
    public void GetsListOfNotes()
    {
        List<Note> notes;
        using (var context = new NoteContext(_dbContextOptions))
        {
            var service = new NoteService(context);
            service.Add(new Note() { Body = "Note A"});
            service.Add(new Note() { Body = "Note B"});

            notes = service.GetNotes();
        }
        
        Assert.Equal(3, notes.Count);
        Assert.Equal("Note 1", notes.ElementAt(0).Body); // assume there's one item already in db
        Assert.Equal("Note A", notes.ElementAt(1).Body);
        Assert.Equal("Note B", notes.ElementAt(2).Body);
    }

    [Fact]
    public void GetsNoteById()
    {
        Note note;
        using (var context = new NoteContext(_dbContextOptions))
        {
            var service = new NoteService(context);
            var item = service.Add(new Note() { Body = "Note X"});

            note = service.GetById(item.Id);
        }
        
        Assert.Equal("Note X", note.Body);
    }
}
```

Add the missing methods, `Add`, `GetNotes`, and `GetById`, into `NoteService`. This suite of tests check adding, getting a list of notes, and getting a note by id. Run the tests to see them fail. *Also recall that we are assuming our database has one note already added.*

Now add the implementations to make the test pass:
```c#
public class NoteService
{
    private readonly NoteContext _context;

    public NoteService(NoteContext context)
    {
        _context = context;
        
        _context.Database.EnsureCreated();
        
        if (!_context.NotesSet.Any())
        {
            _context.NotesSet.Add(new Note() { Body = "Note 1"});
            _context.SaveChanges();
        }
    }

    public Note Add(Note note)
    {
        EntityEntry<Note> entityEntry = _context.Add(note);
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

As you can see the `NotesSet` in the `DbContext` is used to add and query the notes from the db. The line:
```
_context.Database.EnsureCreated();
```
will create the tables based on the structure of the `Note` model. *Also note one item is added when the table is empty.*

**Update and Delete implementations have been skipped for this tutorial.**

### Using the NoteService

To utilize the `NoteService` in our controller, we'll first have to first make it available for dependency injection. In `Startup.cs`, add the following line after adding the db context:
```c#
services.AddTransient(typeof(NoteService));
```
For more info about `AddTransient`, see this link on [Service Lifetimes and Registration Options](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/dependency-injection#service-lifetimes-and-registration-options).

Going back to the `NotesControllerTest`, let's add some new tests:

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

Let's update the `NotesController`:
```c#
private readonly NoteService _noteService;

public NotesController(NoteService noteService)
{
    _noteService = noteService;
}

// GET api/notes
[HttpGet]
public IEnumerable<Note> Get()
{
    return _noteService.GetNotes();
}

// GET api/notes/5
[HttpGet("{id}", Name = "GetNote")]
public IActionResult Get(int id)
{
    var todoItem = _noteService.GetById(id);
    if (todoItem == null)
    {
        return NotFound();
    }
    return new ObjectResult(todoItem);
}

// POST api/notes
[HttpPost]
public IActionResult Post([FromBody] Note note)
{
    if (note == null)
    {
        return BadRequest();
    }

    _noteService.Add(note);

    return CreatedAtRoute("GetNote", new Note { Id = note.Id}, note);
}
```

The `NoteService` is injected in the constructor. 

For getting the list of items, `IEnumerable<Note>` works nicely with the returned `List<Note>` from `GetNotes()`.

For getting by id, a `Name` parameter has been added to the attribute, for use in the `POST` section. The response type has been updated to `IActionResult`. An `ObjectResult` is returned that wraps the model being returned.

For creating a new note, `IActionResult` is also used. `CreatedAtRoute` utilizes the `Name = "GetNote"` from the attribute in `GET api/notes/{id}` to fill in the `Location` header that the test requires.

The returned location header looks like:
```
Location: http://localhost:5000/api/Notes/2
```

The in-memory database is pretty useful, but we'll lose our data if the hosted app shuts down. Let's take a look at adding a persistent storage.

**Git tag:** [dotnet-mysql-start](https://github.com/xtreme-fredrich-ombico/dotnet-rampup/tree/dotnet-mysql-start)

**Up next:** [[Adding a persistence layer]]

**References**  
[Configuring DbContext](https://docs.microsoft.com/en-us/ef/core/miscellaneous/configuring-dbcontext)  
[Service Lifetimes and Registration Options](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/dependency-injection#service-lifetimes-and-registration-options)  
[HTTP Location](https://en.wikipedia.org/wiki/HTTP_location)  