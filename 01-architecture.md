1\. ARCHITECTURAL LAYER AND STEP



For our project, we have chosen to develop a University Lost and Found Management System. This system will allow students to report lost items, publish found items, search for belongings, and submit claims to recover their properties.



We have chosen a Three-Tier Architecture, which consists of three main layers:



&#x20;1-Presentation Layer



This is the user interface through which students and administrators interact with the system. It allows users to register, log in, report lost or found items, and search for available items.



2-Application / Backend Layer



This layer handles the main operations and business logic of the system. It receives requests from the presentation layer, validates information, manages authentication, processes user actions, and communicates with the database.



3-Data Layer



This layer is responsible for storing and retrieving information. It manages user accounts, lost and found item records, categories, and claims.



Our main focus in this assignment is the Application / Backend Layer and its connection to the Data Layer.



&#x20;-Main Backend Processing Steps:



1\. A user performs an action, such as reporting a found item.

2.The backend receives the request through an API endpoint.

3\. The system validates the submitted information and checks user permissions.

4\. The backend processes the request and communicates with the database.

5\. The system returns a response to the user.



This architecture separates responsibilities and allows different parts of the application to be developed independently.



&#x20;  2.COMPONENTS OF THE BACKEND



The backend of our University Lost and Found Management System will consist of the following components:



1\. API Routes



These define the endpoints through which the frontend communicates with the backend. They handle requests such as registering users, logging in, reporting lost items, and searching for found items.



2\. Controllers



Controllers receive incoming requests, coordinate the required operations, and return appropriate responses to users.



3\. Business Logic/Services



This component contains the main rules and operations of the system. It handles processes such as creating item reports, updating item information, submitting claims, and checking whether a user is allowed to perform certain actions.



4\. Authentication and Authorization



This component verifies user identities and manages access permissions. It ensures that students and administrators can only perform actions permitted by their roles. Passwords will be securely hashed before being stored.



5\. Database Management



This component handles communication with the database. It stores, updates, retrieves, and manages information about users, lost items, found items, and claims.



6\. File and Image Storage



This component manages photographs uploaded by users when reporting lost or found items. Images will be stored using an external cloud storage service, while their references will be saved in the database.



Together, these components ensure that the backend can process requests, manage information, protect user accounts, and support the main functions of the application.



&#x20;   3. REASON FOR CHOOSING THE TECHNOLOGY



For our backend we have selected the following technologies:



1\. Node.js



Node.js will be used as the backend runtime environment. We chose it because it allows us to use JavaScript on the server side and efficiently handle multiple incoming requests.



2\. Express.js



Express.js will be used as the backend framework. It simplifies the creation of API routes, request handling, and communication between the frontend and backend.



3\. PostgreSQL



PostgreSQL will be used as our relational database management system. We chose it because our application requires organized data and relationships between users, items, categories, and claims.



4\. Prisma ORM



Prisma will be used to simplify communication between the backend and PostgreSQL. It makes database queries easier to manage and helps maintain a structured database.



5\. JSON Web Tokens (JWT) and bcrypt



JWT will be used to manage user authentication, while bcrypt will be used to hash passwords securely. These technologies will help protect user accounts and restrict access to authorized users.



6\. Cloudinary



Cloudinary will be used to store and manage images uploaded by users. This allows us to keep image files separate from the main database.



7.Render



Render will be used to host and deploy our backend application online, making it accessible to users through the Internet.



Conclusion



We selected these technologies because they are suitable for building a reliable, secure, and maintainable backend system. They are also well documented, widely used, and appropriate for a university-level project. Their combination provides the necessary tools to manage users, process requests, store information, and support the main features of our University Lost and Found Management System.

