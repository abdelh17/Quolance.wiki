# Security

To ensure secure access for freelancers and clients, our system leverages key security measures, with several enhancements planned for future implementation.

1. **OAuth2 and SSO Integration:**  
   Users will be able to securely log in through SSO providers like Google and GitHub, reducing password storage and enhancing security by leveraging trusted third-party authentication.

2. **Spring Security Framework:**  
   Spring Security manages authentication flows, session handling, and access control, enforcing role-based permissions (freelancer, client, admin) for protected resources.

3. **Cross-Site Request Forgery (CSRF) Protection:**  
   CSRF tokens will be generated and validated to secure user sessions, especially for sensitive actions and API calls.

4. **API Security and Role-Based Access:**  
   Secure API access and role-based management will limit permissions based on user roles, with unauthorized access attempts receiving RESTful error responses (401/403).

5. **Security Logging and Monitoring:**  
   Logs of login attempts and access requests will allow monitoring for unusual activity, further supported by periodic security audits and updates.

**Extra**:
When logged in and trying to make a call to an endpoint, the authenticated user is fetched and verified in our service layer. This makes sure that if a user intercepts a request made and modifies  it, or platform prevents unauthorized access and operations on resources that do not belong to the person. For example, when a client tries accessing his projects, the authenticated user is fetched from our security layer, and passed to the service layer that extracts the id of the user and returns only the resources that belong to him. 

Example:
In a controller, we have functions like the one below:
```java
  public ResponseEntity<ProjectDto> createProject(@RequestBody ProjectDto projectDto) {
        User client = SecurityUtil.getAuthenticatedUser();
        ProjectDto project = clientService.createProject(projectDto, client);
        return ResponseEntity.ok(project);
    }
```
User is fetched and passed to the client service.

In the security configurations, we have lines of code like the one below:
```java
     .requestMatchers(antMatcher("/api/client/**")).hasRole("CLIENT")
```
This ensures that endpoints that start with `/api/client` can only be accessed by users with the `CLIENT` role.

These measures aim to provide a secure and user-friendly experience, with a roadmap for ongoing improvements to strengthen security further.