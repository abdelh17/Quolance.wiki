# Name Conventions

### Code
  - CamelCase for variable names
  - Class type (repository, service, controller, dto ) appended to the principal class name.   
    EX: UserRepository, UserService, UserController, UserDto
  - Function, methods and variables have a descriptive name, where the first letter is not capitalized. (ex `getProjectByClientId()`)
  - Enumerated values are capitalized. (Example for project status: `PENDING`, `APPROVED`, `REJECTED_AUTOMATICALLY`)

### Branch names and pull requests
  - Branches and pull requests must contain the work type (backend/frontend/bug) and the associated issue number.