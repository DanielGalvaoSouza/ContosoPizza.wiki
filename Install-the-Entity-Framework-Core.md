From the terminal, run the following command:

**dotnet add package Microsoft.EntityFrameworkCore.Sqlite**

This command adds the NuGet package that contains the EF Core SQLite database provider and all its dependencies, including the common EF Core services.

**dotnet add package Microsoft.EntityFrameworkCore.Design**

This command adds packages required for the EF Core tools.

**dotnet tool install --global dotnet-ef**

This command installs dotnet ef, the tool you'll use to create migrations and scaffolding.

If dotnet ef is already installed, you can update it with dotnet tool update --global dotnet-ef.