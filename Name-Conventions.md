# Name Conventions

### Code
  - CamelCase for variable names
  - Class type (repository, service, controller, dto ) appended to the principal class name.   
    EX: UserRepository, UserService, UserController, UserDto
  - Function, methods and variables have a descriptive name, where the first letter is not capitalized. (ex `getProjectByClientId()`)
  - Enumerated values are capitalized. (Example for project status: `PENDING`, `APPROVED`, `REJECTED_AUTOMATICALLY`)

### Branch names and pull requests
  - Branches must contain the work type (backend/frontend/bug) and the associated issue number.
  - Pull requests also contain the issue number they are associated to, but follow a specific format.
  - For PRs made after the first release and before the 8th iteration, the format is as follows:
    ```
    <type> : <Issue description> for <issue #>
    examples: 
       feat: Implementation of UI for freelancer profile page for #106
       test: Implemented unit tests for jobs for #197
     ```
  - PRs made starting from iteration 8 have the following format: 
    ```
    <type> : <issue #> <Issue description>
    examples: 
       bugfix: #304 Fixed integration tests failing due to foreign key constraints on table "projects"
       feat: #172 Client/freelancer can receive notifications in-app 
    ```
  - The <type> description is any of the following: `test`, `chore`, `bugfix`, `fix`, `feat`, `docs`.
  - New types can be introduced if we deem them necessary to easily categorize them.