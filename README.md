# Hotel Reservations

![.NET 6](https://img.shields.io/badge/.NET%206-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![Entity Framework Core](https://img.shields.io/badge/EF%20Core-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white)

A hotel reservation management application built with ASP.NET Core MVC and Entity Framework Core.

## Features

- Room management
- Reservations and associated clients
- Client and user management
- Razor views, validation and database migrations

## Getting started

The project targets .NET 6. Install a compatible SDK and configure a local SQL Server instance. This is an older project; use a development environment rather than exposing it publicly without updating its dependencies.

```bash
git clone https://github.com/VladiHack/HotelReservations.git
cd HotelReservations/HotelManager
dotnet restore
```

Review the database context and application settings, and point them to a disposable development database. The application applies migrations at startup.

```bash
dotnet run
```

Open the local address displayed in the console.

## Project structure

| Directory | Purpose |
| --- | --- |
| `Controllers/` | MVC controllers |
| `Models/` | Data models |
| `Views/` | User interface |
| `Validators/` | Validation logic |
| `Migrations/` | Database migrations |
| `wwwroot/` | Static assets |


---

[More projects by Vladimir Boychev](https://github.com/VladiHack)
