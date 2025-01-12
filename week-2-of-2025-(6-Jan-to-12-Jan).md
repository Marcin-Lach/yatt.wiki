## 2025-01-08 (Wed)

Solution initialization with projects
- Tasks.Api - .net 9 web api project for tasks CRUD
- Tasks.Domain - .net 9 class library for data models

### 2025-01-08 recap

Plan for today was to just get started, and that's exactly what I've done. Better to do 1 step every day, than few steps once a year.


## 2025-01-09 (Thu) 

[Tag day0002](https://github.com/Marcin-Lach/yatt/releases/tag/day0002)

- Added Rest API for Tasks - CRUD operations

### 2025-01-09 recap

Not very productive day. Just added a simple CRUD API for Tasks aka WorkItems and test cases in .http file. Need to align the naming of things.


## 2025-01-10 (Fri) 

[Tag day0003](https://github.com/Marcin-Lach/yatt/releases/tag/day0003)

- Renamed types to avoid using "Task" since it is a wildly used .net type. Instead I'll call them WorkItems.
- return list of WorkItems instead of dictionary

### 2025-01-10 recap

One very small step forwards. Renaming files and types in VS Code was easy.


## 2025-01-11 (Sat)

[PR #1](https://github.com/Marcin-Lach/yatt/pull/1)

- Added OpenAPI spec generation on build

### 2025-01-11 recap

Really quick one. Just added a MSBuild targets to create the OpenApi spec and store it a reference point.

## 2025-01-12 (Sun)

[PR #2](https://github.com/Marcin-Lach/yatt/pull/2)

- improved Open API spec 
    - use TypedResults
    - use fluent API methods when defining endpoints

### 2025-01-12 recap

Got an OpenApi spec that has all the required information. Good end of the week.  

![image](https://github.com/user-attachments/assets/4820b410-088e-424f-9ab2-f1e5731461d8)



