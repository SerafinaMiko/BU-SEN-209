



1\. SHAPE-OF-SYSTEM DECISION AND REASON



For our project, we have decided to develop a web-based University Lost and Found Management System using a Three-Tier Architecture.



The system will consist of three main layers:



1\. PRESENTATION LAYER (Frontend)



This layer provides the user interface through which students and administrators interact with the application. Users will be able to register, log in, report lost or found items, search for belongings, and submit claims using a web browser.



2\. Application Layer (Backend)



This layer handles the main operations and business logic of the application. It processes user requests, validates information, manages authentication, and communicates with the database.



&#x20;3. DATA LAYER (Database)



This layer stores and manages information such as user accounts, lost and found items, categories, and claims.



We have also decided to organize the backend into separate modules, including User Management, Item Management, Search and Filtering, Claims Management, and Administration.



&#x20;  Reasons for Our Decision



We chose a web-based system because it allows students to access the platform from different devices, including smartphones, tablets, and computers, without installing a separate application.



The Three-Tier Architecture provides a clear separation of responsibilities, making the application easier to develop, maintain, test, and update.



The modular backend structure also allows different functionalities to be managed independently, improving the organization and future scalability of the system.



&#x20;2. Database Decision and Hosting Plan



For our database, we have chosen PostgreSQL as our relational database management system (RDBMS).



PostgreSQL is suitable for our application because the system contains different types of related information, such as users, items, categories, and claims.



&#x20;Database Structure



Our database will contain the following main tables:



&#x20;  1. Users Table



Stores user information, including user ID, full name, email address, password hash, and role.



&#x20;  2. Items Table



Stores information about lost and found items, including item ID, title, description, category, location, image reference, date, and status.



&#x20;  3. Categories Table



Stores item categories such as electronics, clothing, books, bags, and accessories.



&#x20;  4. Claims Table



Stores information about users who claim to own found items, including claim ID, user ID, item ID, claim details, and claim status.



These tables will be connected through relationships to maintain organized and consistent data.



\*\*Hosting Plan\*\*



We plan to use Supabase to host and manage our PostgreSQL database in the cloud.



Our backend application will be deployed using Render, while Supabase will provide the cloud database service.



Cloudinary will be used for storing and managing uploaded item images.



This arrangement will allow the frontend, backend, database, and image storage to operate as separate services while communicating through the Internet.



&#x20;   3. What to Buy and What to Build



To develop our University Lost and Found Management System, we will use existing technologies and services while building the main application features ourselves.



&#x20;   What to Buy / Use



We plan to use the following existing tools and services:



1\. Node.js: For running the backend JavaScript application.

2\. Express.js: For creating backend routes and handling HTTP requests.

3\. PostgreSQL: For managing relational data.

4\. Supabase: For hosting and managing our PostgreSQL database.

5\. Prisma ORM: For communicating with the database and managing database queries.

6\. Cloudinary: For storing and managing images uploaded by users.

7\. Render: For deploying and hosting our backend application.

8\. GitHub: For version control, repository management, and team collaboration.



These technologies will reduce development complexity and allow us to focus on the main functionality of our application.



&#x20; What to Build



We will develop the following features specifically for our system:



1\. User Registration and Login: Allows students and administrators to create accounts and access the platform securely.

2\. Lost Item Reporting: Allows students to report items they have lost by providing descriptions, dates, and locations.

3\. Found Item Reporting: Allows users to publish information about items they have found.

4\. Search and Filtering: Allows students to search for items by name, category, location, and status.

5\. Item Claiming System: Allows users to submit claims to recover items they believe belong to them.

6\. Administrator Dashboard: Allows administrators to manage users, review reports, and supervise claims.

7\. Item Status Management: Allows the system to track whether an item is lost, found, claimed, or returned.





