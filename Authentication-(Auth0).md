## Content
1. [Synchronization Between Auth0 Database and Ours](#synchronization-between-auth0-database-and-ours)


## Synchronization Between Auth0 Database and Ours
* To manage user state upon successful authentication, we use an effect called `handleUserAuthenticated` located in `UI/src/app/store/effects/user.effects.ts`. 
* This effect ensures that user data is current and properly synchronized with our backend services.
<img src="https://github.com/user-attachments/assets/9330400a-07ca-4d90-807c-2ba8247f1c09" width="60%" align="centre">

_The flow chart of authentication logic_

<img src="https://github.com/user-attachments/assets/cbb033a9-1bbe-47fe-9f0a-ab6d2de335c3" width="60%" align="center">

_The sequence diagram of login_