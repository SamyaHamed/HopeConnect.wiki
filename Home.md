# **HopeConnect - Supporting Orphaned Children in Gaza After War**

![ChatGPT Image May 19, 2025, 03_36_46 PM (1)](https://github.com/user-attachments/assets/0455db61-3bc3-4cc8-b647-999966b626bd)

Welcome to the HopeConnect Wiki! Here you’ll find clear documentation to help you understand and contribute to our platform connecting orphans with donors, sponsors, and volunteers.

***

## **Description**
HopeConnect is a RESTful API backend that links verified orphanages, sponsors, volunteers, and donors with orphans in Gaza to empower and support them. In order to effectively manage and track humanitarian aid in real time, this platform seeks to establish a transparent and reliable environment.

***
## **Project gool**
The HopeConnect project seeks to create a safe and dependable backend API system to assist Gaza's orphaned children following war. By matching volunteers with confirmed orphanages, the system helps with donations, sponsorships, and volunteer work. With an eye towards real humanitarian impact via technology, it guarantees openness, responsibility, and efficiency in delivering aid.

***
## **Core Features**
1. **Orphan Profile Management**
Maintain detailed profiles for each orphan, including:

* Name

* Age

* Education status

* Health condition

2. **Sponsorship and Donation System**
Support orphans through:

* Monthly sponsorships

* One-time donations

* Targeted aid

3. **Donation categories include:**

General Needs

* Educational Support

* Medical Assistance

* Emergency Relief

This includes secure online payments and transparent donation tracking.

4. **Volunteer and Service Matching**
Volunteers can register their skills (e.g., teaching, healthcare, mentorship), and the system matches them with orphanage needs based on expertise and availability.

5. **Transparency and Trust Mechanisms**

* Donor dashboards with detailed reports

* Donor reviews and ratings

6. **Emergency Response System**

* Ability to create urgent campaigns for crisis situations

* Notifications via email and in-app alerts

7. **Shipment Tracking and Logistic Requests**

* Real-time shipment tracking

* Status and location updates

* Linked logistics requests

8. **User Roles and Permissions**
Role-based access for different types of users:

* Admins

* Donors

* Sponsors

* Volunteers
Includes secure authentication and authorization mechanisms.

9. **Secure and Scalable Architecture**

* High-level data privacy

* Scalable infrastructure to support growth and increased usage

10. **API Documentation and Testing**

* REST/GraphQL APIs fully documented using Swagger

11. **External API Integration**

* Stripe for secure credit card donations

* Email Alert systems to notify users automatically in emergencies

***
## **Dependencies**
1- **Spring Boot Starters**
> * spring-boot-starter-data-jpa: Provides data access and persistence support using JPA (Java Persistence API).

> * spring-boot-starter-web: Adds essential web features including RESTful web services.

> * spring-boot-starter-mail: Enables email sending capabilities.

> * spring-boot-starter-test: Provides testing dependencies for Spring Boot applications.

2- **Database**
> * mysql-connector-j: JDBC driver for connecting Java applications to MySQL databases.

3- **Validation**
> * jakarta.validation-api: API for bean validation (e.g., annotations like @NotNull).

4- **Code Reduction**
> * lombok: Library to reduce boilerplate code like getters, setters, constructors.****

5- **Payment Integration**
> * stripe-java: Stripe’s official Java client library to integrate secure credit card payments.

6- **API Documentation**
> * springdoc-openapi-starter-webmvc-ui: Automatically generates OpenAPI (Swagger) documentation for RESTful APIs.
