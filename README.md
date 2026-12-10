# Task Manager API

A RESTful Task Manager API built with ASP.NET Core 8, Entity Framework Core, and SQL Server (LocalDB).

## Features
- Full CRUD operations for tasks
- Entity Framework Core with code-first migrations
- Swagger / OpenAPI documentation
- Proper HTTP status codes (200, 201, 204, 404)

## Setup
```bash
dotnet ef migrations add InitialCreate
dotnet ef database update
dotnet run
```
Open `https://localhost:<port>/swagger` to try the endpoints.

## Endpoints
| Method | Route            | Description        |
|--------|------------------|--------------------|
| GET    | /api/tasks       | List all tasks     |
| GET    | /api/tasks/{id}  | Get one task       |
| POST   | /api/tasks       | Create a task      |
| PUT    | /api/tasks/{id}  | Update a task      |
| DELETE | /api/tasks/{id}  | Delete a task      |
