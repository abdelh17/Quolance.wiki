# Infrastructure and Tools

## Overview
This section provides a breakdown of the infrastructure and tools required for development, testing, deployment, and maintenance of the project. It clarifies tech choices and helps developers quickly understand the project.

## 1. Programming Languages & Frameworks
- **Backend:**  
  - Language: Java
  - Framework: Spring Boot
  - Package Managment: Apache Maven

- **Frontend:**  
  - Language: TypeScript  
  - Framework/Library: React.js, Next.js

## 2. Development Tools
- **Code Editor / IDE:** Visual Studio Code, IntelliJ IDEA
- **Version Control:** GitHub for code repository, collaboration, and issue tracking  
- **Continuous Integration:** GitHub Actions for CI/CD pipelines  
- **Code quality:** SonarCloud for code smells, security issues and test coverage on the pipeline. _SonarQube for IDE_ plugin for local development.
- **Containerization:** Docker for containerizing the application and simulating external services (e.g., DB, APIs, SMTP server).

## 3. Databases
- **Primary Database:** PostgreSQL

## 4. Security
- **Authentication:** OAuth2 (SSO) to ensure secure access.

## 5. Libraries and Dependencies
- **Testing:** JUnit / Mockito for unit tests; Testcontainers for integration tests, JaCoCo fro code coverage, Cypress for end-to-end tests  
- **Logging and Monitoring:** SL4J
- **API Documentation:** Swagger UI and Postman to generate API documentation and test endpoints.

## 6. Deployment Tools
- **Hosting Platform:** VPS on ~~Oracle Cloud Platform~~ (until April 2nd) Hostinger , Vercel, Supabase
- **SMTP Server:** Container locally, Postmark in production 
- **CI/CD Pipelines:** GitHub Actions configured for automated builds, tests, and deployments

## 7. Project Management Tools
- **Issue Tracking:** GitHub for tracking tasks and stories  
- **Documentation:** GitHub Wiki for project level documentation. Documentation also available in individual stories and Pull Requests.  
- **Communication:** Discord for team communication and updates  

## 8. Development Workflow
- **Branching Strategy:** Trunk-based development  
- **Code Review:** Pull requests on GitHub, with assigned reviewers and approval checks. Codeowners are assigned for different parts of the application, and their approval is **mandatory**.  
- **Automated Testing:** Triggered by each pull request using GitHub Actions
- **Code Quality scan:** Triggered on each pull request on the main branch by GitHub Actions, and on the main branch after merging.
- **Automated deployment:** **Backend:** triggered after new code is merged to the main branch, after tests successfully pass. **Frontend:** A preview environment is set up on each PR to ensure the main site will not break. 


## 9. Infrastructure (visualized)
![v3-diag-quolance](https://github.com/user-attachments/assets/b3d81226-0d7b-4a3a-adac-eb10b0b08a51)
