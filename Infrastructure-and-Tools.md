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
- **Containerization:** Podman (Docker) for containerizing the application and simulating external services (e.g., DB, APIs, SMTP server) during integration testing.

## 3. Databases
- **Primary Database:** PostgreSQL
- **In-memory Caching:** Redis

## 4. Security
- **Authentication:** Okta for Single Sign-On (SSO) to ensure secure access.

## 5. Libraries and Dependencies
- **Testing:** JUnit / Mockito for unit tests; Cypress for end-to-end tests  
- **Logging and Monitoring:** Datadog for system health monitoring and alerts
- **API Documentation:** Swagger UI to generate API documentation

## 6. Deployment Tools
- **Container Orchestration:** Kubernetes
- **Hosting Platform:** AWS 
- **CI/CD Pipelines:** GitHub Actions configured for automated builds, tests, and deployments

## 7. Project Management Tools
- **Issue Tracking:** GitHub and Jira Issues for tracking tasks and stories  
- **Documentation:** GitHub Wiki for project documentation  
- **Communication:** Discord for team communication and updates  

## 8. Development Workflow
- **Branching Strategy:** Trunk-based development  
- **Code Review:** Pull requests on GitHub, with assigned reviewers and approval checks  
- **Automated Testing:** Triggered by each pull request using GitHub Actions

## 9. Naming Conventions  
- **Repositories:** Use CamelCase for naming repositories (e.g., `MyProjectRepo`).  
- **Branches:** Use meaningful branch names, such as `feature/login-page` or `fix/bug-101`.  
- **Commits:** Follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) guidelines:  
  - `feat:` for new features  
  - `fix:` for bug fixes  
  - `docs:` for documentation updates  
  - `refactor:` for code changes that neither fix a bug nor add a feature  
  - `test:` for adding or modifying tests


## 10. Infrastructure (visualized)
![image](https://github.com/user-attachments/assets/b1b9e403-72da-47d6-98e8-6d58075b1fd4)
