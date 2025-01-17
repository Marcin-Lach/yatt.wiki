## 2025-01-13

Some work done after midnight around OpenApi spec generation (PR #1 and PR #2)


## 2025-01-14

The application now uses 2-layer architecture - API and Data layers

- moved the in-memory collection of WorkItems into Domain project
- created the IWorkItemRepository abstraction to manage CRUD operations, registered as Scoped to get a fresh instance for each HTTP request
- registered the in-memory WorkItem collection as a Singleton, to preserve the items across separate HTTP requests, and injected into WorkItemRepository
- added a redirection to `/openapi/v1.json` for development environment
- injected IWorkItemRepository into every endpoint

### 2025-01-14 recap

Again, the only time to do some work was at very late evening. Not much of brain power left after whole day of living, but I'm happy that I made some progress. It was so silent and peaceful at home at that time.


## 2025-01-15

### 2025-01-15 recap

null


## 2025-01-16

### 2025-01-16 recap

null


## 2025-01-17

- added toggling the completeness of Task
- added first unit tests with TUnit

### 2025-01-17 recap

2 days break after I got info about landing a job. It was a well-deserved rest.  
Today I've added "logic" - toggling the completeness of WorkItem. Also added a new project for unit testing, using [TUnit](https://github.com/thomhurst/TUnit) framework, which utilizes new [Microsoft Testing Platform](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-platform-intro?tabs=dotnetcli).

## 2025-01-18

TODO
- get all endpoint to filter out by completeness of task
- set up github actions for building and running tests, triggering for PRs and pushes to main
- set up .editorconfig so that code cleanup works as I want it to
- persist data in external data store (Postgres DB?)
- set up .Net Aspire of docker compose
- group WorkItems into groups

### 2025-01-18 recap


