1. From the terminal, run the following command:

> **dotnet add package Microsoft.EntityFrameworkCore.Sqlite**

2. This command adds the NuGet package that contains the EF Core SQLite database provider and all its dependencies, including the common EF Core services.

> **dotnet add package Microsoft.EntityFrameworkCore.Design**

3. This command adds packages required for the EF Core tools.

> **dotnet tool install --global dotnet-ef**

4. This command installs dotnet ef, the tool you'll use to create migrations and scaffolding.

If dotnet ef is already installed, you can update it with 
> **dotnet tool update --global dotnet-ef.**