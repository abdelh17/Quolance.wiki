# Testing Plan and Continuous Integration 

## Testing plan 

To ensure the platform delivers a high-quality experience for both freelancers and clients, a comprehensive testing plan will be implemented. The main testing stages include:

### Unit Testing:

Focus on individual components, services, and utility functions in both the frontend (React) and backend (Spring Boot). Spring Boot services and controllers will be tested using JUnit and Mockito to validate business logic and service interactions.

### Integration Testing:

Ensure that different modules work together seamlessly. Integration tests in the backend are powered by Testcontainers. It allows us to simulate a real environment with a real database, all in containers that are brought up and down between tests. Integration tests mainly test the platform from the point of view of the backend, particularly the controllers. They first create and save the entities that will be needed for a specific action, then call an endpoint with variables and assert the responses as well as the state of the application after the test.

Example:
```java 
  @Test
    void getProjectByIdIsOkWhenClosedAndVisibilityNotExpired() throws Exception {
        //Arrange
        Project project = projectRepository.save(EntityCreationHelper.createProject(ProjectStatus.CLOSED, LocalDate.now().plusDays(2), client));

        //Act
        String response = mockMvc.perform(get("/api/freelancer/projects/" + project.getId())
                        .session(session))
                .andExpect(status().isOk())
                .andReturn()
                .getResponse()
                .getContentAsString();

        //Assert
        Map<String, Object> projectResponse = objectMapper.readValue(response, LinkedHashMap.class);
        assertThat(projectResponse)
                .containsEntry("id", project.getId().intValue())
                .containsEntry("projectStatus", "CLOSED")
                .containsEntry("projectStatus", project.getProjectStatus().name());
    }
```

In the above test, a project is saved with the values that are needed to check that a project is returned when it is closed and the visibility has not expired. Then, a get request is made to the endpoint, the status response is checked and the response is returned to be evaluated. The assertions check that the response contains what is expected and make sure everything behaves the way it should.

### End to end Testing
End-to-end tests using tools like Cypress will validate that workflows on the platform (such as project creation, bidding, candidate selection) function correctly.

### API Testing via Swagger and Postman:

Testing of REST APIs using tools like Postman and Swagger will ensure that the backend endpoints handle requests and return correct responses, even under edge cases. This is mainly done manually during the development to guide the developers into covering all cases.

### User Acceptance Testing (UAT):

The final product will be reviewed by stakeholders to validate that the platform meets business requirements and is user-friendly. This is done through the user interface.

## Continuous Integration (CI) Strategy
To maintain code quality and streamline the development process, a robust CI strategy will be implemented:

### CI Pipeline Setup:

The CI pipeline will be configured using Github Actions to automate testing and deployment processes.
Every new code commit will trigger automated builds and run unit tests, ensuring early detection of bugs or errors.

### Automated Testing:

The pipeline will run the entire suite of unit and integration tests automatically. If any tests fail, the build will stop, and the issues will be reported to the developers immediately, preventing the code from being merged with the main branch.

### Code Quality and Linting:

Tools like SonarQube or ESLint (for React) will be integrated into the CI pipeline to perform static code analysis, ensuring that the code adheres to quality standards and best practices. The scans will report the test coverage as well as highlight any new issues that are introduced to the code base, like in the image below:
![image](https://github.com/user-attachments/assets/f1d99d06-8f6b-400c-81ef-f1422d51cef5)


### Deployment Automation:

Upon successful builds and testing, the CI system will automatically deploy the application to development or staging environments using Docker or Kubernetes for deployment.

### Continuous Feedback:

The pipeline will provide real-time feedback on every code change, helping us to improve code quality incrementally and making the integration of new features smoother.
