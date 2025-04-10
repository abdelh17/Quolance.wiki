# Deployment Plan and Infrastructure 

Every 2 iterations, the team will review what was produced to assess the progress of the project. The internal stakeholders will sign off.

At each release, the stakeholders will review the functionalities and determine whether they are satisfying, need more work or if they want to change some requirements.

The deployment on the cloud will happen just after the second release, when the platform will be stable and tested locally by friends and family.

Family and/or friends will get to try the platform sometime between Release 1 (nov 10) and Release 2 (jan 26). (They did on our computers. The real tests happen between release 2 and 3)

The platform was tested by friends and family during the month of January, under supervision. They left comments on what they think needs to be improved and a meeting will be planned by the team to discuss the recommendations after the second release to address the concerns and deploy a first version.

~~The activities related to deployment are already underway, with decisions taken to host the Springboot backend on a VPS hosted on Hostinger, the database hosted on Neon and the frontend on Vercel. Caddy will be used on the VPS. The SMTP server that will be used is temporarily Sendgrid, while we evaluate how many emails need to be sent and how this provider allows us to scale.~~

~~The backend is deployed on a virtual private server (VPS) hosted on Oracle Cloud Platform.~~ The database is hosted on Supabase and the frontend on Vercel. The SMTP server that is used is Postmark. Environment variables are securely encrypted and communicated to the VM during the CI/CD pipeline process. Remaining secrets are securely stored in GitHub Secrets. Deployment is automated to update the version on the VM whenever changes are made to the main branch. Our deployed site is the following: [quolance.com](https://quolance.com)

The night before the capstone presentations in the EV atrium, so on April 2nd, Oracle Cloud Platform informed us they cancelled our hosting services because we reached the end of our free trial (even though we were on a pay-as-you-go basis and had a credit card on the account). This made us go back to Hostinger, where we deployed at 3AM on the day of the presentation.

**Deployment diagram**


![XPBDJiCm48JlUOfLxuLxL4NDZw2HAXIKt107rt6Z1MD7tWsbGhmxJYXfL8ZgwywtunbxJImSTsywCBPMi4WrAiCB-0p0dwV4sGCfzmohLQtUKQee2hw2a_REMSFArAFwGNtmpGj1tBOQfM2qfYUz0Uw5PCyEiagWFg2f8ItBVgvnvuGxJbSdGhvEDvUjGzD0OYrVsvvqX4OHmTOsA2yK](https://github.com/user-attachments/assets/857a709b-012a-4937-bbb1-d9935b9d13cb)


