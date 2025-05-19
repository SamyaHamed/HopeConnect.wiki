## Backend Architecture

Our backend system is designed based on the **Model-View-Controller (MVC)** architecture, which helps separate concerns and organize the code efficiently:

- **Model:** Represents the data and business logic (e.g., database entities, validation).  
- **View:** Defines how data is presented to clients, such as JSON responses in REST APIs.  
- **Controller:** Handles incoming HTTP requests, interacts with the Model, and returns responses.

This architecture improves maintainability, scalability, and makes the code easier to test.

We also use other architectural concepts like:

- **Layered architecture:** separating service, repository, and controller layers.  
- **JWT-based authentication** for secure user sessions.  
- **RESTful API principles** for standardized endpoint design.

***
## **The project follows the following package structure**

<img width="531" alt="Screenshot 2025-05-19 at 17 18 14" src="https://github.com/user-attachments/assets/8994c8b0-2f5b-46b4-ae62-d6c258e6e872" />



