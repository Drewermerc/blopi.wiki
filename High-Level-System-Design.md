# Blopi high level system design
### Content
* [Definitions and Acronyms](#definitions-and-acronyms)
* [Abstract](#abstract)
* [Goal/Objectives](#goalobjectives)
    - [StakeHolders](#stakeholders)
* [Assumptions](#assumptions)
* [Limitations & Unknowns](#limitations--unknowns)
* [Out of Scope](#out-of-scope)
* [Proposal](#proposal)
    - [Architecture](#architecture)
        - Phase 1: Description
        - Phase 2: Next Steps
        - [Architecture Diagram Description](#architecture-diagram)
        - Architecture Diagram
        - [External Components](#external-components)
        - [Owned Components](#owned-components)
        - [End-to-End flow: Sequence Diagram](#end-to-end-flow-of-api-rest-sequence-diagram)
    - [Data Structures](#data-structures)


### Definitions and Acronyms
- API: Application programming interface.
- REST: Representational state transfer.
- RESTful: Typically used to refer to web service implementing REST architecture.
- Spring boot: Open-source java-base framework used to create micro services.
- UI: User Interface.
- Angular: Application design framework and development platform for creating efficient and sophisticated single-page apps.
- React: Javascript library to build UI.
- Vue: Javascript framework to build UI.
- HTTP: Hypertext Transfer Protoco is a protocol which allows the fetching of resources, such as HTML documents.
- SSL: Secure Sockets Layer, is an encryption-based Internet security protocol with the purpose of ensuring privacy, authentication, and data integrity in Internet communications.
- Container: Standard unit of software that packages up code and all its dependencies so the application runs quickly and reliably from one computing environment to another.
- MIT License: Permissive license by Massachusetts Institute of Technology used in open-source software.

### Abstract
This project aims to build an API REST that administrate a basic blog functionalities.

### Goal/Objectives
Provide a suitable API REST for a blog. This will provide to users that want to implement a blog to practice how to consume an API or make an UI with framework like Angular, React or Vue or simply learn how to make an API.

Additionally, this project target the open-source software development community, to share the code of this project, as long as guidance/practice used in its development.

#### Stakeholders
- Project owner: [@Drewermerc](https://github.com/Drewermerc)
- Users: Anyone interest in using this API.
- Open-source community: Anyone interested in using software for learning  purposes or those allowed by MIT License.

### Assumptions
- This is a **high level design**, is not meant to hold specific of implementation of the presented components on this system.
- Data communication between components will be by using DTOs.
- Next steps(Phase 2) section attempts to reflect feedback, is not be considered **final**, it may be update continuously.

### Limitations & Unknowns
- The API only permit to create user with 2 type of roles like Administrator and Editor

### Supported use-cases
- System is able to create user as administrator or editor
- Create, update and delete posts
- Get all or by specific number of posts
- Create, update user information
- Delete user only as administrator
- Query specific post
- User Authentication

### Out of scope
- This project will not deploy for everyone can access to API. Which user that want use this API will have to make the deployment.
- Make an UI to proof this API
- Implement a plugin or theme system

## Proposal

### Architecture
The proposed API will use a **containers** approach. Architecture will be developed in multiple **phases**. This document covers **Phase 1**, although details for an upcoming are considered **out of scope**, note for next steps will be considered **Phase 2**.

#### Phase 1: Description
Relies on start container application and when it is running a HTTP client getting grant access through authorization server after these send a HTTP Request and it is receive by a Controller that decide if want to log in, log out or create, update or delete user or posts or only get one or all posts through a Service that connect with a Repository that send a query to Database. Database send the data to Repository, Repository send the data to Service, Service to Controller and Controller Response HTTP Request with the data.

#### Phase 2: Next steps
The following are features consider for upcoming development.

- Comments system: Consider to include a comments system on each post.
- Email verification: Consider to include email verification when a user it is created
- SSL: Implement a secure connection between client and server

#### Architecture Diagram
In the following components part of API. Note the following: The project will be divide in 2 phases. This document's emphasis relies on **Phase 1** of system, and will have the following architecture.

#### Diagram

[[diagrams/Blopi-arch-diagram.png]]

#### Owned components
- **Controller:** Will allow HTTP request and response it through endpoints 
- **Service:** Process the request and get data from repository
- **Repository:** Will send queries to mysql database to get infotmation
- **Mysql:** Database to store all data about user and posts

#### End-to-end flow of API REST sequence diagram

[[diagrams/Blopi-create-user-flow.png]]