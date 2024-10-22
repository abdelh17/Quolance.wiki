# Name Conventions

### Code
  - CamelCase for variable names
  - Class type (repository, service, controller, dto ) appended to the principal class name.   
    EX: UserRepository, UserService, UserController, UserDto

### Commit Structure

We use conventional commit messages to automate versioning and changelog generation. Each commit message should be structured as follows:

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

#### Types

- `feat`: A new feature
- `fix`: A bug fix
- `docs`: Documentation only changes
- `style`: Changes that do not affect the meaning of the code
- `refactor`: A code change that neither fixes a bug nor adds a feature
- `perf`: A code change that improves performance
- `test`: Adding missing tests or correcting existing tests
- `chore`: Changes to the build process or auxiliary tools and libraries
- `ci`: Changes to our CI configuration files and scripts
- `vercel`: Changes related to Vercel deployment

#### Example

```
feat: add new button component

This new button component includes hover and focus states.

Closes #123
```