# Integration Tests with Testcontainers

An ASP.NET Core customer API with integration tests that start a PostgreSQL container using Testcontainers. The tests cover creating, reading, updating, and deleting customers.

To run the tests locally, start Docker and run `dotnet test IntegrationWithTestContainerSolution.sln` from the repository root. The sample targets .NET 7, which is no longer supported.
