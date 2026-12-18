# TodoListAPI

### ASP.NET Core MVC and REST API application with Identity, user-level authorization, EF Core and SQL Server

TodoListAPI is a .NET 10 application for managing personal todo lists and tasks through an MVC interface and authenticated REST API endpoints.

Both interfaces operate on the same SQL Server database and enforce resource ownership using the authenticated user's Identity identifier.

The implementation covers authentication, user-scoped data access, asynchronous database operations, dedicated API contracts and EF Core Code-First migrations.

---

## Engineering Highlights

| Area | Implementation |
|---|---|
| Authentication | ASP.NET Core Identity with cookie-based authentication |
| Authorization | Controller-level authorization and resource ownership checks |
| Data isolation | User-scoped queries for lists and tasks |
| API design | Dedicated request and response contracts with HTTP status codes |
| Data access | Asynchronous EF Core queries, LINQ projections and read-only tracking optimization |
| Database management | SQL Server, Code-First migrations and relational data modeling |
| Browser workflows | Razor views, POST-based operations and anti-forgery validation |

---

## Application Architecture

The application exposes two interfaces that share authentication, persistence and resource ownership rules.

| Component | Responsibility |
|---|---|
| ASP.NET Core Identity | Account registration, authentication and user sessions |
| ProfileController | MVC workflows for managing lists and tasks |
| TodoApiController | Authenticated REST API endpoints |
| TodoContracts | Request and response models for API communication |
| ApplicationDbContext | Identity persistence and todo data access |
| SQL Server | Relational storage for application and Identity data |

Both controllers receive their dependencies through ASP.NET Core dependency injection.

[View application configuration](TodoListAPI/Program.cs)

---

## Authentication and Resource Ownership

ASP.NET Core Identity manages user registration, login, logout and authenticated sessions.

Both the MVC and API controllers require authentication through the `[Authorize]` attribute.

The application resolves the current user's identifier through `UserManager<IdentityUser>` and uses it to constrain database queries.

### List ownership

Before adding a task, the application verifies that the requested list belongs to the authenticated user.

```csharp
var listExists = await _context.TodoLists.AnyAsync(list =>
    list.TodoListId == listId &&
    list.UserId == userId);
```

If the list does not exist or belongs to another user, the operation returns `404 Not Found`.

### Task ownership

Task completion checks ownership through the parent list.

```csharp
var task = await _context.TodoTasks
    .Include(task => task.TodoList)
    .FirstOrDefaultAsync(task =>
        task.TodoTaskId == taskId &&
        task.TodoList.UserId == userId);
```

This ensures that task operations are scoped to lists owned by the authenticated user.

[View REST API controller](TodoListAPI/Controllers/Api/TodoApiController.cs) · [View MVC controller](TodoListAPI/Controllers/ProfileController.cs)

---

## MVC Interface

Authenticated users can:

- View their personal todo lists and associated tasks
- Create new lists
- Add tasks to existing lists
- Mark tasks as completed

The profile page loads the user's lists together with their related tasks using an asynchronous EF Core query.

```csharp
var lists = await _context.TodoLists
    .Where(list => list.UserId == userId)
    .Include(list => list.Tasks)
    .AsNoTracking()
    .ToListAsync();
```

`Include()` loads the related tasks, while `AsNoTracking()` avoids unnecessary entity tracking for read-only presentation.

MVC operations that modify application data use POST requests with anti-forgery validation.

```csharp
[HttpPost]
[ValidateAntiForgeryToken]
```

[View Razor implementation](TodoListAPI/Views/Profile/Index.cshtml)

---

## REST API

The REST API exposes authenticated endpoints for managing user-owned lists and tasks.

| Method | Endpoint | Purpose | Success response |
|---|---|---|---|
| `GET` | `/api/todolists` | Retrieve the user's lists and tasks | `200 OK` |
| `POST` | `/api/todolists` | Create a new list | `201 Created` |
| `POST` | `/api/todolists/{listId}/tasks` | Add a task to an owned list | `200 OK` |
| `PUT` | `/api/todotasks/{taskId}/done` | Mark an owned task as completed | `204 No Content` |

The API uses the same ASP.NET Core Identity authentication session as the MVC interface. API clients must supply a valid authentication cookie.

### Create a list

`POST /api/todolists`

```json
{
  "title": "Project planning"
}
```

### Add a task

`POST /api/todolists/1/tasks`

```json
{
  "title": "Review application requirements"
}
```

### Retrieve lists and tasks

`GET /api/todolists`

Example response:

```json
[
  {
    "todoListId": 1,
    "title": "Project planning",
    "tasks": [
      {
        "todoTaskId": 1,
        "title": "Review application requirements",
        "status": false
      }
    ]
  }
]
```

### Mark a task as completed

`PUT /api/todotasks/1/done`

The operation updates the task status and returns `204 No Content` on success.

The identifiers shown above are illustrative. Use the identifiers returned by the application when testing the endpoints.

### Error responses

| Status | Scenario |
|---|---|
| `400 Bad Request` | Missing or invalid request data |
| `401 Unauthorized` | Missing or invalid authentication |
| `404 Not Found` | Requested list or task does not exist or is not owned by the authenticated user |

[View REST API implementation](TodoListAPI/Controllers/Api/TodoApiController.cs)

---

## API Contracts

The API uses dedicated C# records to define request and response models.

| Contract | Purpose |
|---|---|
| `CreateListRequest` | Input for creating a todo list |
| `AddTaskRequest` | Input for adding a task |
| `TodoListResponse` | List identifier, title and associated tasks |
| `TodoTaskResponse` | Task identifier, title and completion status |

LINQ projections map database entities into response contracts before JSON serialization.

This keeps the public API structure separate from EF Core navigation properties and excludes internal ownership identifiers from the response.

[View API contracts](TodoListAPI/Contracts/TodoContracts.cs)

---

## Data Model

The application extends the ASP.NET Core Identity persistence model with two entities.

### TodoList

| Property | Purpose |
|---|---|
| `TodoListId` | Primary key |
| `Title` | List name |
| `UserId` | Identifier of the owning Identity user |
| `Tasks` | Collection of related tasks |

### TodoTask

| Property | Purpose |
|---|---|
| `TodoTaskId` | Primary key |
| `Title` | Task description |
| `Status` | Completion state |
| `TodoListId` | Foreign key referencing the parent list |
| `TodoList` | Navigation property to the parent list |

Each user can own multiple lists, and each list can contain multiple tasks.

[View TodoList](TodoListAPI/Models/TodoList.cs) · [View TodoTask](TodoListAPI/Models/TodoTask.cs)

---

## EF Core and Database Migrations

The application uses Entity Framework Core Code-First with SQL Server.

`ApplicationDbContext` extends the Identity database context and provides access to the application entities.

```csharp
public DbSet<TodoList> TodoLists => Set<TodoList>();
public DbSet<TodoTask> TodoTasks => Set<TodoTask>();
```

The included migrations create the Identity schema and the relational tables required for todo lists and tasks.

Database operations use asynchronous EF Core methods, including `AnyAsync()`, `FirstOrDefaultAsync()`, `ToListAsync()` and `SaveChangesAsync()`.

[View ApplicationDbContext](TodoListAPI/Data/ApplicationDbContext.cs) · [View migrations](TodoListAPI/Data/Migrations)

---

## Configuration

The SQL Server connection string is configured in `TodoListAPI/appsettings.json` using the `ConnectionStrings:TodoConnection` configuration key.

The default development configuration uses:

| Setting | Value |
|---|---|
| SQL Server instance | `.\SQLEXPRESS` |
| Database | `TodoDB` |
| Authentication | Windows Integrated Security |

The application checks for the connection string during startup before registering the database context.

Adjust the connection string to match your local SQL Server environment.

---

## Running Locally

### Prerequisites

- .NET 10 SDK
- SQL Server or SQL Server Express
- Entity Framework Core CLI tools (`dotnet-ef` 10.x) for command-line database setup
- Visual Studio 2026 or another compatible development environment (optional)

### 1. Clone the repository

```bash
git clone https://github.com/AlanRacic/TodoListAPI.git
cd TodoListAPI
```

### 2. Restore dependencies

```bash
dotnet restore
```

### 3. Configure the database

Review the `TodoConnection` connection string in `TodoListAPI/appsettings.json` and update it if required.

### 4. Apply the database migrations

From the repository root, run:

```bash
dotnet ef database update --project TodoListAPI --startup-project TodoListAPI
```

Alternatively, use the Visual Studio Package Manager Console with `TodoListAPI` selected as the default project:

```powershell
Update-Database
```

This creates or updates the database, including the Identity and todo schemas.

### 5. Run the application

```bash
dotnet run --project TodoListAPI --launch-profile https
```

Default development addresses:

| Protocol | Address |
|---|---|
| HTTPS | `https://localhost:7265` |
| HTTP | `http://localhost:5107` |

### 6. Explore the application

1. Open the application in your browser.
2. Register a new account and sign in.
3. Open **My Lists**.
4. Create a list and add several tasks.
5. Mark a task as completed.
6. Open `/api/todolists` in the same authenticated browser session to inspect the JSON response.

To observe user-level data isolation, sign out and register a second account. The second account starts with its own empty collection of lists.

---

## Technology Stack

| Area | Technologies |
|---|---|
| Language | C# |
| Framework | .NET 10, ASP.NET Core MVC, ASP.NET Core Web API |
| Authentication | ASP.NET Core Identity, cookie authentication |
| Authorization | Controller authorization, resource ownership checks |
| Data access | Entity Framework Core, LINQ |
| Database | SQL Server |
| Database management | Code-First migrations |
| API design | REST endpoints, request and response contracts, JSON |
| Presentation | Razor, Bootstrap |

---

## Design Scope

TodoListAPI focuses on authenticated application workflows, resource ownership and relational data access across MVC and REST API interfaces.

The controllers use `ApplicationDbContext` directly to keep the implementation straightforward and make authorization checks, query composition and persistence operations easy to inspect.

The project demonstrates how multiple users can manage their own data within a shared application and database.

---

## License

This project is licensed under the [MIT License](LICENSE).
