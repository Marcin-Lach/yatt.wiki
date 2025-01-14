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

TODO:

- toggling the completeness of Task
- set up .editorconfig so that code cleanup works as I want it to

### 2025-01-15 recap

