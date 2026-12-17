# Stock Portfolio Management System

A web-based stock portfolio management application built using ASP.NET Core Web API, C#, Entity Framework Core, and SQL Server.

## Overview

This project helps users manage their stock holdings and track their investment portfolio.

## Technologies Used

- C#
- ASP.NET Core Web API
- Entity Framework Core
- SQL Server
- RESTful APIs
- Visual Studio 2022

## Features

- Manage stock holdings.
- Add new stock investments.
- Retrieve portfolio holdings.
- Calculate total invested amount.
- Manage portfolio data using REST APIs.

## Project Structure

```text
StockPortfolioManagement/
├── Controllers/
├── Models/
├── Data/
├── Services/
├── Program.cs
├── appsettings.json
├── StockPortfolioManagement.csproj
└── README.md
```

## Prerequisites

Install the following:

- .NET SDK (the version specified by the project).
- SQL Server.
- SQL Server Management Studio (SSMS), optional.
- Visual Studio 2022 or Visual Studio Code.

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/agrawal-kartik/Stock-market-Portfolio-.git
```

### 2. Open the project

Navigate to the downloaded folder and open the `.csproj` file or solution file in Visual Studio.

### 3. Configure the database

Update the connection string in `appsettings.json` to match your local SQL Server configuration.

### 4. Restore dependencies

```bash
dotnet restore
```

### 5. Apply database migrations

If the project uses Entity Framework Core migrations:

```bash
dotnet ef database update
```

### 6. Run the application

```bash
dotnet run
```

The API will run at the local URL displayed in your terminal.

## API Testing

You can test the REST API endpoints using:

- Postman
- Swagger UI (if configured)

## Author

Kartik Agrawal

## License

This project is available for educational and portfolio purposes. Add a suitable open-source license if you want to permit reuse and redistribution.
