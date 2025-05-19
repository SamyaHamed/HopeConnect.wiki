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
