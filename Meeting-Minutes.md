# Iteration 1
## Meeting #1 : September 9
### Attendees : Full team
### Absences: None
### Note taker: Abdelkader
### Duration : 45 mins
### Discussion:
- Selection of the project idea, with decisions made on basic features and user types
- Decided that we would split the team into three sub teams that would work on separate features/sides of the platform. Team 1 (Abdelkader, Oussama, Zakaria), Team 2 (Adel, Chems, Francesco), Team3 (Abdelmalek, Ismail, Sathu) and Anes would be floating between the three.
- Abdelkader is team lead.
- Split the project proposal into different parts to complete it by the deadline.
### Action items:
- Abdelkader, Zakaria, Anes and Chems were tasked with evaluating different tools and frameworks to use in the project.

## Meeting #2 : September 14
### Attendees : Full team
### Absences: None
### Note taker: Abdelkader
### Duration : 30 mins
### Discussion:
- The full team went over the project proposal and made some changes where needed. 

## Meeting #3 : September 18
### Attendees : Abdelkader, Anes, Chems, Zakaria
### Absences: Abdelmalek, Oussama, Ismail, Sathu, Adel, Francesco
### Note taker: Chems
### Duration : 2h
### Discussion:
- It was decided that the team breakdown decided earlier (3 sub teams) would not work, at least not at the early stages of the development.
- It was decided that the team will be split into backend and frontend for development, with Anes, Chems, Francesco, Adel and Ismail in the frontend, and Abdelkader, Abdelmalek, Oussama, Sathu and Zakaria in the backend.
- Abdelkader is lead in backend and Chems is lead in frontend.

### Frameworks debated:
#### Spring Boot:
Advantages:
- The people that will mostly touch the backend are fluent in Spring, and it is not new to them.
- Easy way to structure the code, since classes can be easily associated to different layers (controllers, services, repository, ...)
- Previous experience of backend team in a spring project, meaning our methods and ways of working will be reused and there is no need to reinvent new ways.
- Lots of online documentation
- Frontend will use React.
- Still TBD: Database system that will be used.

Cons:
- Can be hard to setup.
- A lot happens in the background that we do not know of, example with Spring Security.

#### Express:
Advantages:
- Can be used by everyone in the team.

Disadvantages:
- New technology for those working in the backend.

#### Django:
Advantages:
- Django provides us with an admin page to handle DB operations and more.
- Easy to set up authentication
- Lots of online documentation
- Easy to integrate external tools like Supabase for the database and user authentication.

Disadvantages:
- Does not promote a good separation of code. 
- New technology for most of the team, including the backend team.

#### Conclusion
- Spring Boot was selected because of the comfort the backend team has with it.
- Did not want to try something new at this stage.
- Will delegate the authentication to an external service, like Okta, to have a more secure authentication process.

### Action items:
- Set up repo and authentication (Abdelkader)
- Find the DB that will be used (Anes, Zakaria)
