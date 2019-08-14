## System Architecture

The UI part of the frontend is built with the Ionic framework which gives us many components. The logical part is handled by Angular.
Cordova allows us to run our web application on mobile devices.

![architecture](https://github.com/macmillen/tool23/blob/master/doc-resources/architecture.png?raw=true)

The heavy lifting on the backend is done by NodeJS. It has two main tasks:
1. Creates the connection between our application and the Firebase API. We use Firebase for authentication.
2. Sits between the application and our MongoDB database to handle all CRUD operations.