1. From the terminal, run the following command:

> **dotnet add package Microsoft.EntityFrameworkCore.Sqlite**

2. This command adds the NuGet package that contains the EF Core SQLite database provider and all its dependencies, including the common EF Core services.

> **dotnet add package Microsoft.EntityFrameworkCore.Design**

3. This command adds packages required for the EF Core tools.

> **dotnet tool install --global dotnet-ef**

4. This command installs dotnet ef, the tool you'll use to create migrations and scaffolding.

If dotnet ef is already installed, you can update it with 
> **dotnet tool update --global dotnet-ef.**

5. Run the following command to generate a migration for creating the database tables:

> **dotnet ef migrations add InitialCreate --context PizzaContext**

In the preceding command:

The migration is given a name of InitialCreate.
The --context option specifies the name of the class in the ContosoPizza project, which derives from DbContext.
A new Migrations directory appears in the ContosoPizza project root. The directory contains a <timestamp>_InitialCreate.cs file describing database changes to be translated to a Data Definition Language (DDL) change script.

6. Run the following command to apply the InitialCreate migration:

> **dotnet ef database update --context PizzaContext**