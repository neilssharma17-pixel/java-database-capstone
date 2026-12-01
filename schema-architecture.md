# Smart Clinic Management System — Architecture

## Section 1: Architecture Summary

The Smart Clinic Management System follows a three-tier web application architecture built using Spring Boot. The presentation tier supports both Spring MVC with Thymeleaf and REST API clients. Thymeleaf is used to render the Admin and Doctor dashboards, while REST APIs provide JSON-based communication for modules such as Appointments, Patient Dashboard, and Patient Records.

The application tier contains Thymeleaf Controllers, REST Controllers, and a shared Service Layer. Controllers receive user requests and delegate business logic to the service layer, which communicates with the appropriate repositories. The data tier uses two databases: MySQL stores structured information, including patients, doctors, appointments, and administrators, while MongoDB stores flexible document-based information such as prescriptions. Spring Data JPA maps MySQL records to Java entities, while Spring Data MongoDB maps prescription documents to Java model objects. This architecture separates presentation, business logic, and data access, making the application easier to maintain and extend.

## Section 2: Numbered Flow of Data and Control

1. **User Interface Layer:** Users access the application through the Admin Dashboard, Doctor Dashboard, or REST API modules such as Appointments, Patient Dashboard, and Patient Records.

2. **Controller Layer:** User requests are received by the appropriate Thymeleaf Controller or REST Controller. Thymeleaf Controllers handle web page requests, while REST Controllers handle API requests and JSON communication.

3. **Service Layer:** The controllers call the shared Service Layer, which processes business logic, performs validations, and coordinates application operations.

4. **Repository Layer:** The Service Layer communicates with either the MySQL Repositories or MongoDB Repository, depending on the type of data being accessed.

5. **Database Layer:** MySQL stores structured application data, including Patient, Doctor, Appointment, and Admin records. MongoDB stores document-based data, such as Prescriptions.

6. **Model Binding:** Retrieved database information is mapped into Java model classes. MySQL uses JPA Entities, while MongoDB uses document models to represent stored information.

7. **Application Response:** The application uses the retrieved models to generate responses. Thymeleaf Controllers return dynamically rendered HTML pages, while REST Controllers serialize data into JSON responses for API clients.