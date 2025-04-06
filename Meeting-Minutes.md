**Below are the meeting minutes held throughout the duration of the project. Please note that the people that are absent from a meeting, are often NOT NEEDED to attend. For efficiency, not all meetings require the full team.**

***

# Iteration 1
## Meeting #1: September 9
**Attendees: Full team**  
**Absences: None**  
**Note taker: Abdelkader**  
**Duration: 45 mins**  
**Discussion:**
- Selection of the project idea, with decisions made on basic features and user types
- Decided that we would split the team into three sub teams that would work on separate features/sides of the platform. Team 1 (Abdelkader, Oussama, Zakaria), Team 2 (Adel, Chems, Francesco), Team3 (Abdelmalek, Ismail, Sathu) and Anes would be floating between the three.
- Abdelkader is team lead.
- Split the project proposal into different parts to complete it by the deadline.
** Action items:
- Abdelkader, Zakaria, Anes and Chems were tasked with evaluating different tools and frameworks to use in the project.

## Meeting #2: September 14
**Attendees: Full team**  
**Absences: None**  
**Note taker: Adel**  
**Duration: 30 mins**  
**Discussion:**  
- The full team went over the project proposal and made some changes where needed.
## Meeting #3: September 18
 **Attendees: Abdelkader, Anes, Chems, Zakaria**  
**Absences: Abdelmalek, Oussama, Ismail, Sathu, Adel, Francesco**  
**Note taker: Chems**  
**Duration: 2h**  

**Discussion:**
- It was decided that the team breakdown decided earlier (3 sub teams) would not work, at least not at the early stages of the development.
- It was decided that the team will be split into backend and frontend for development, with Anes, Chems, Francesco, Adel and Ismail in the frontend, and Abdelkader, Abdelmalek, Oussama, Sathu and Zakaria in the backend.
- Abdelkader is lead in backend and Chems is lead in frontend.

**Frameworks debated:**
1. Spring Boot:  
   - Advantages:  
     - The people that will mostly touch the backend are fluent in Spring, and it is not new to them.
     - Easy way to structure the code, since classes can be easily associated to different layers (controllers, services, repository, ...)
     - Previous experience of backend team in a spring project, meaning our methods and ways of working will be reused and there is no need to reinvent new ways.
     - Lots of online documentation
     - Frontend will use React.
     - Still TBD: Database system that will be used.

   - Disadvantages:  
     - Can be hard to setup.
     - A lot happens in the background that we do not know of, example with Spring Security.
     - 
2. Express:
   - Advantages:
     - Can be used by everyone in the team.

   - Disadvantages:
     - New technology for those working in the backend.

3. Django: 
   - Advantages:
      - Django provides us with an admin page to handle DB operations and more.
      - Easy to set up authentication
      - Lots of online documentation
      - Easy to integrate external tools like Supabase for the database and user authentication.

   - Disadvantages:
     - Does not promote a good separation of code.
     - New technology for most of the team, including the backend team.

**Conclusion**
- Spring Boot was selected because of the comfort the backend team has with it.
- Did not want to try something new at this stage.
- Will delegate the authentication to an external service, like Okta, to have a more secure authentication process.

**Action items:**
- Set up repo and authentication (Abdelkader)
- Find the DB that will be used (Anes, Zakaria)

# Iteration 2
## Meeting #1: October 2
**Attendees: Full team**  
**Absences: None**  
**Note taker: Zakaria**  
**Duration: 3 hours**  
**Discussion:**  
- Determined the requirements
- Discussed the difficulty posed by Okta based authentication (Abdelkader)
- Listed the user stories to be worked on in the project, mainly in the first release.
- It was decided that for the first release, users should be able to register, add projects, submit proposals and select the final candidate. Obviously, this is subject to change.
- Discussed who would work on which user stories and determined how to separate the load between members based on the external workload/ responsibilities of the team.
- Made a basic domain model to be improved.
- Gave points to user stories
- Speed the user stories into the different iterations (I2-I4)
- Discussed cicd/logging/containerization and when each should be implemented and by who.
- Split the project proposal into different parts to complete it by the deadline.
- Split the documentation workload across the team.
- Decided to leave for later the discussion on logging and A/B testing, Beta testing.  

**Action items:**  
- Find a solution to the Okta issues, drop it if need be. (Abdelkader)
- Complete the domain model/architecture (Chems)
  ![IMG_7476](https://github.com/user-attachments/assets/b924e5e8-e78e-47b8-a530-35b09c987704)
  ![IMG_7478](https://github.com/user-attachments/assets/788fd208-b111-4025-af93-46b06a152cc4)

## Meeting #2: September 12
**Attendees: Abdelkader, Anes, Chems**  
**Note taker: Abdelkader**  
**Duration: 40 mins**  
**Discussion:**  
- Went through the problems faced with Okta
1. Settings unclear about roles and profiles.
2. API hard to use for authentication since some permissions are not available through the UI.
3. Hosted authentication and registration pages are not customizable enough.
4. Access token hard to get when using Okta.
5. Documentation not up to date.

- Decided to abandon Okta because it was too much trouble and we are running out of time.
- Decided to go back to basic Spring Security.

# Iteration 3
## Meeting #1: October 20
**Attendees: Abdelkader, Anes, Adel, Chems, Francesco, Ismail**  
**Absences: Malek, Oussama, Sathu, Zakaria**  
**Note taker: Abdelkader**  
**Duration: 1h30**  
**Discussion:**  
- Frontend meeting.
- Split the tasks for iteration 3 and redefined our priorities.
- Discussed the availabilities of the team.
- **Anes** demoed how to use a template for code consistency in the frontend
- **Abdel** demoed how to use GitHub issues

**Action items:**  
- Make a document to explain how to run the backend (**Abdel**)
- Setup postman suite (**Abdel**)

## Meeting #2: October 21
**Attendees: Abdelkader, Malek, Oussama, Sathu, Zakaria**  
**Absences: Adel, Anes, Chems, Francesco, Ismail**  
**Note taker: Oussama**  
**Duration: 1h**  
**Discussion:**  
- Discussed how to setup everyone's environment
- Went over what has already been implemented (authentication)
- Discussed the limitations of Postman that can only have 3 people in a team in the free tier.
- Went over how to use Swagger UI.
- Split the backend tasks between the team.  

**Action items:**  
- **Oussama** to implement the class diagram ASAP
- **Zakaria** to find a solution to the Postman problem. (Probably will save the suite on every change and send it in the dedicated Discord channel)

# Iteration 4
## Meeting #1: October 30
**Attendees: Abdelkader, Adel, Anes, Chems, Francesco, Ismail, Malek, Zakaria**  
**Absences: Oussama, Sathu**  
**Note taker: Francesco**  
**Duration: 3 hours**  
**Discussion:**  
- Confirmed the scope of the work for the first release (ie. functionalities that will be implemented)
- Decided to host the system if we have the time
- Decided to target 3 days before the release date to complete the development work, leaving us buffer dates to handle bugs (if any) and make any adjustments/corrections necessary
- Discussed the flow of events in the application.
- Decided the fields that will be used in the most important entities.
- Got confirmation from **Chems** that the authentication is being reworked both at the frontend and backend to have OAuth2
**Action items:**  
- Continue the development.
  ![F5AD2C1D-8732-42BF-B51C-D4B43538854D_1_105_c](https://github.com/user-attachments/assets/67071ece-7abb-49b4-83fb-ff83d2bd897e)

![BC3122B1-34CE-4870-A740-E482855AACA0_1_105_c](https://github.com/user-attachments/assets/343f569a-a082-4d47-8d69-b8ac6e884d6d)

## Meeting #2: October 31
**Attendees: Abdelkader, Malek, Zakaria, Oussama, Sathu**  
**Absences: Adel, Anes, Chems, Francesco, Ismail**  
**Note taker: Malek**  
**Duration: 30 minutes**  
**Discussion:**  
- Backend team was brought up to date with the discussion the frontend team had the night before.  

**Action items:**  
- Continue the development.

## Meeting #3: November 1
**Attendees: Adel, Anes, Chems, Francesco, Ismail**  
**Absences: Abdelkader, Malek, Zakaria, Oussama, Sathu**  
**Note taker: Anes**  
**Duration: 90 minutes**  
**Discussion:**  
- Chems demoed authentication.
- More guidelines about the UI and components to use were given.  

**Action items:**  
- Continue the development.

## Meeting #4: November 7
**Attendees: Anes, Abdelkader, Chems, Zakaria**  
**Absences: Adel, Francesco, Malek, Ismail, Oussama, Sathu**  
**Note taker: Abdelkader**  
**Duration: 60 minutes**  
**Discussion:**  
- Desired features of the release 2.
- How we will separate the work among the team
- What to do in case we have teammates that are struggling.
- Verified that not much of the development for iteration 4 is left to do.
- We decided that for release 2:
    - The entire process from the moment a project is created to the moment a freelancer accepts an offer should be complete. This means all the possible workflows when statuses are changes, applications/projects are cancelled and more.
    - The entire authentication system needs to be completed. This means making sure OAuth2 with external providers is fully functional.
    - The email sending system needs to be completed and emails sent when various actions happen on the platform. (Account creation, admin notification of new projects, password reset and more)
    - The testing, particularly in the backend needs to be reworked to make use of mocks and not use real DBs.
    - On site notification system with websockets.
    - Improvement of the UI, to have everything accessible from the user viewpoint without having to navigate to hidden URLs.
    - Start planning for the rollout of AI features.  

**Action items:**  
- Continue the development.

# Iteration 5
## Meeting #1: November 12
**Attendees: Everyone**  
**Absences: None**  
**Note taker: Ismail**  
**Duration: 2h**  
**Discussion:**  
Task distribution for iteration 5.
Discussion on business requirements:
1. **Project Details**
   1. **Expiration**:
       - A project expires 1 week after creation (default).
       - Upon expiration, the project status changes to **closed**.
       - After being closed, it remains **publicly visible** for 3 additional days.

   2. **Project Status**:
       - Possible statuses: **pending**, **rejected**, **open**, **closed**.
       - Once **closed**, a project cannot be reopened.

   3. **Visibility**:
       - **Client (owner)**: Can view projects with all statuses.
       - **Freelancers/Public**: Can only view projects that are **open** or **closed**.

2. **Freelancer Selection & Communication**
   1. **Freelancer Selection**:
       - A client can select **only 1 freelancer** per project.
       - Once a freelancer is selected, the project is **closed**.
       - Clients can view and contact multiple freelancers before making a selection.

   2. **Manual Closing**:
       - A client can manually **close** a project.
       - Projects cannot be modified once they are **open** (approved).

3. **Information Access**
   1. **Access Control**:
       - **Client**: Can view freelancer information.
       - **Freelancer**: Can view client information **only if selected** for the project.

4. **Application Management**
   1. **Application Status**:
       - Possible statuses: **applied**, **accepted**, **rejected**.
       - Once submitted, a freelancer's application **cannot be modified**.
       - Freelancers can **delete** their application (via DELETE HTTP).
       - To update an application, the freelancer must **delete** the existing one and **submit a new** application.

# Iteration 6
## Meeting #1: December 3
**Attendees: Everyone - 1**  
**Absences: Oussama**  
**Note taker: Francesco**  
**Duration: 1h**  
**Discussion:**  
- Introduction of Fadi, new member in the team.
- Separation of tasks in iteration 6, especially considering that it falls at the end of the semester during finals, and partly during the holidays.
- It was decided that:
  - Malek and Sathu would work on the file storage system, for phots and maybe documents.
  - Chems would work on the notification system using web sockets with Abdel and Zakaria.
  - Adel will lead the blog/feed section part of the project. He will work with Oussama and Fadi.
  - Abdel will write integration tests and make them work in GitHub Actions.
  - Anes will continue on the dashboards.
  - Francesco will work on the user settings page.
  - Anes and Zakarias will work on the profile pages.
  - Ismail will rework the authentication workflow in the frontend.
- Adel is to give his plan for the blog to Abdel after the finals.
- Abdel is to hold a meeting with Adel, Oussama and Fadi to discuss the blog/feed feature.

## Meeting #2: December 11
**Attendees: Abdel, Adel, Fadi, Oussama**  
**Absences: The rest of the team**  
**Note taker: Abdel**  
**Duration: 20mins**  
**Discussion:**  
- High level description of the feature was given by Abdel.
- We want a page where users can publish and read posts.
- Users would need to be authenticated to access the feature.
- Users would be able to write, read, update, delete posts. They will also be able to comment and react to other people's posts.
- The team can take inspiration from how other platforms like Facebook, Twitter, Reddit and others do it.
- Adel is to discuss with Fadi about the backend-frontend coordination.

# Iteration 7
## Meeting #1: December 31
**Attendees: Everyone**  
**Absences: None**  
**Note taker: Abdelkader**  
**Duration: 1h**  
**Discussion:**  
- Separation of tasks in iteration 7
- The team went through a walkthrough of the app to see what is missing and what needs to be fixed.
- We targeted that after release 2, most of the work left should be AI related and to add extra features, meaning that the application needs to be functional and ready for real users at the end of iteration 2.
- Deployment should try to be tackled in iteration 7, at the latest before release 2. (Abdel)
- It was discussed how paging is going to be necessary moving forward, to only return from the backend subsets of the data. (Malek, Sathu)
- Since most of the highlighted issues from th walkthrough have to do with the frontend, Anes and Ismail are the ones in charge of fixing them.
- We need to remove userIds from our endpoints and start using a username. Zakaria will handle this part.
- If there is time and if it is not too complex for our current work, Zakaria will make it so that our entities have a UUID instead of a regular id.

## Meeting #2: Jan 7
**Attendees: Abdel, Adel, Oussama**  
**Absences: The rest of the team**  
**Note taker: Abdel**  
**Duration: 1h**  
**Discussion:**  
- Abdel checked progress of blog feature with Adel and Oussama for the backend.
- Abdel gave comments about the next steps for the feature. 
- Adel was tasked with removing the Thread View components, as they are not relevant to our platform.
- Adel was also tasked with writing tests.
- Oussama was tasked with working on the comments and reactions on posts.
- It was decided to wait for iteration 8 before seriously tackling the code smells detected by Sonar.
- Adel is going to work with Fadi next iteration on the frontend of the blog feature, since Fadi can't do it all alone.

# Iteration 8
## Meeting #1: January 14
**Attendees: Everyone**  
**Absences: None**  
**Note taker: Zakaria**  
**Duration: 1h**  
**Discussion:**  
- Separation of tasks in iteration 8
- Discussion on the tests held with friends
- We decided to push the deployment to after the release until we address their comments.
- Main problem they had was when registering, they do not get any real feedback after they validate their email, the whole process is confusing, they are not brought back to the main page. To be fixed later.
- Decided to still look at how we will deploy, but not do it yet.
- We decided to deploy the backend on a VPS, provider TBD. The frontend will likely go on Vercel, since they are the ones who developed NextJs. The database will go on Neon and we still need to look into SMTP providers.
- We discussed the need to write clean code and everyone in the backend will from now on use the SonarQube for IDE plugin on IntelliJ.
- Adel and Oussama were tasked with updating the class diagram and domain model.
- Malek was tasked with determining the most important unit test in the backend.
- Abdelkader was tasked with determining the 2 most important integration tests in the backend.
- Francesco was tasked with continuing on the frontend tests and determining the 2 most important e2e tests in the frontend.
- Everyone gave an update on their tasks.
- We determined that the next step after the release would be deployment ASAP and starting on the AI features as soon as possible.
- Adel, Fadi, Oussama and Abdelkader had a discussion about the blog, where they decided to implement the search feature of the blog in the next iteration if they start running out of time.

# Iteration 9
## Meeting #1: January 28
**Attendees: Everyone**  
**Absences: None**  
**Note taker: Malek**  
**Duration: 1h**  
**Discussion:**  
- Separation of tasks in iteration 9
- We had in the previous iteration decided to delay the deployment of the platform while we fix some major issues. We highlighted these issues in the meeting and assigned them to someone to fix so we can deploy.
- We decided to move away from Hostinger for the hosting platform for the backend and instead host the VPS on Oracle Cloud Platform. The database will be hosted on Supabase, the SMTP server is Postmark. These were selected because we found a free tier with Oracle Cloud. For now, we still plan on keeping the frontend on Vercel.
- Discussed the development of AI features and decided that it will be started in this iteration, or the next if there is not enough time.
- **Zakaria** will be in charge of coordinating the AI features.
- **Malek** and **Sathu** are in charge of implementing a rate limiter solution.
- **Ismail** is in charge of fixing the UI issues.
- **Anes** is in charge of adding and improving the pages for unauthenticated users.
- **Adel**, **Fadi** and **Oussama** are responsible for the blog.
- **Abdel** is in charge of fixing backend defects and changing the generation method for IDs.
- **Francesco** is in charge of connecting the code coverage of Cypress tests to the Sonar scan that runs in the pipeline.

## Meeting #2: January 29
**Attendees: Adel, Fadi, Oussama**  
**Absences: Everyone else**  
**Note taker: Fadi**  
**Duration: 1h**  
**Discussion:**  
- Run through the features of the blog.
- Separation of tasks.
- Found bugs to fix.
- Fadi let Adel and Oussama know about the endpoints that need changes or about new endpoints he needs.
- Design decisions.

# Iteration 11
## Meeting #1: February 25
**Attendees: Everyone**  
**Absences: None**  
**Note taker: Abdel**  
**Duration: 1h**  
**Discussion:**  
- Separation of tasks in iteration 11
- Discussion on chat system feature
- Overview of current state of the project
- Discussion between frontend devs to fix some UI issues.
- Discussed the results we got from our current users and how we plan on integrating new users to our testing.
- Decided that at the end of this iteration, we would ask more friends to try the application and flag issues, if any.

# Iteration 12
## Meeting #1: March 10
**Attendees: Everyone**  
**Absences: None**  
**Note taker: Zakaria**  
**Duration: 1h**  
**Discussion:**  
- Separation of tasks in iteration 12
- Discussion on where to add notifications
- Discussion on replacing GitHub authentication because private email addresses do not work well.
- Discussed a bug where clients see in their dashboard projects that belong to other clients. (Highlighted by an external user)
- Discussion on the chat system, and who it should be available to (decided that it is only between freelancer and client accounts, no FL-> FL or CL->CL)
- Added a QA person (Oussama) to test the application in prod and local environments, creating multiple accounts and performing common actions to try and find defects before they occur.
- Moved Oussama away from the blog, as it needs to be done this iteration. Adel works on reporting blog posts and their verification by admins, while Fadi completes the UI.
- Spoke about the chatbot and the possibility to downsize it, depending on how the development goes.

# Iteration 13
## Meeting #1: March 24
**Attendees: Everyone**  
**Absences: None**  
**Note taker: Abdel**  
**Duration: 1h**  
**Discussion:**  
- Separation of tasks in iteration 13
- Discussed the end of the project.
- Assigned testing tasks to everyone in the team. Everyone is responsible for testing that the app works well and that there are no problems. If any bugs are found, they need to be flagged.
- **Abdelkader** talked about the test users feedback.
- **Chems** talked about changing the UI and adding AI features.
- Reminded the team of the capstone poster presentation
- Discussed the poster and who would design it.

## Meeting #2: March 31
**Attendees: Rest of the team**  
**Absences: Adel**  
**Note taker: Abdel**  
**Duration: 30mins**  
**Discussion:**  
- Discussion on bugs found.
- Review of the poster and modifications.
![image](https://github.com/user-attachments/assets/d21ea840-6b9b-4450-91df-f10b51db23ec)


## Meeting #3: April 3
**Attendees: Rest of the team**  
**Absences: Adel**  
**Note taker: Abdel**  
**Duration: 10mins**  
**Discussion:**  
- After presentation congratulations
- Recap of the few tasks left
- Group photo!
![image](https://github.com/user-attachments/assets/e1ade30b-4f3d-4822-a07d-0b399c34b5fb)




