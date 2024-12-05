# System Architecture

## Architecture description

### Architecture style

**Crisis Guard** uses a traditional client-server architecture for the application itself, with the front-end acting as a REST client, and the back-end as a REST server. This was chosen because:
- client-server architecture is a tried and tested model with very good software support
- access through web browsers makes Crisis Guard more easily accessible then, e.g. a desktop application
- client-server separation allows for much easier and more compartmentalized development then a monolithic application

### Subsystems - client-side

- Front-end UI - displays reports and natural disasters, as well as allowing log-in and administration
- AJAX subsystem - asynchronously communicates with the REST endpoints in the server to fetch and update data

### Subsystems - server-side

- Database instance
    - A separate DBMS process used to store reports, user information and other relevant information
- REST server
    - Notification process - used to asynchronously send notifications when a confirmed disaster event has occured
    - OAuth subystem - used to confirm user credentials using 3rd party login information
    - REST endpoint subystem - handles REST requests, fetches and updates database contents

### Data storage

Crisis Guard uses a single instance of **PostgreSQL** running in a separate process on the same physical machine as the REST server.<br>
A single instance is used as data storage is largely focused only on relational data storage in the form of diaster reports, so multiple instances would not provide much benefit.


### Network protocols

Crisis Guard, being a REST application, communicates over **HTTP** using GET, PUT, POST and DELETE methods.<br><br>
In a typical transaction, the client sends a request to one of the endpoints in the REST server. Depending on the request, the server either performs a database operation and returns the result, or sends a request to a 3rd party API and returns the result.
<br>
A notable exception is the notification process, which works asynchronously. It periodically (every couple of seconds) checks if a new disaster has been reported. If it has, it sends a request to a 3rd party notification API to send a notification to all affected users.

### Hardware constraints

The front-end requires an internet connection, a graphics card and an estimate of at least a gigabyte of RAM to render.<br><br>
The server requires a mutiprocessor machine with enough storage for the database system. A quad-core processor system with at least an estimated 2 gigabytes of RAM and 10 gigabytes of hard drive space should be enough. No graphics card is needed. This should, of course, scale with the amount of concurrent users using Crisis Guard

## Architecture style - reasoning

Crisis Guard's primary goal is to speed up the delivery of information about extreme weather events to relevant citizens. As such, our focus is on the following:
- accessibility and portability
- system reliability
- real-time information delivery

Additionally, as developers, our focus was on:
- separation of concerns
- ease of maintenance and development
- ease of communication with 3rd party services

Eventually, we decided on a REST client-server web application as the best architectural style, as it is extremely common and well-supported style, and allows the greatest accessibility, while also being easy to maintain and deploy.
Additionally, communication with services such as OAuth and Firebase is easy to implement.

We also considered the architectural style of a mobile application - although it would allow more flexibility in providing real-time notifications to users, it would have far more overhead for the user, as it would be necessary to install the application itself. Additionally, it is more time-consuming to develop and deploy than an equivalent web-application.

## System organization - front-end

### UI
The user interface is built in Javascript, using the React framework, and consists of a central map display with pins corresponding to recent reports and disasters, as well as an OAuth 2.0 login screen and an interface to allow submitting new reports.

### AJAX subsystem
The front-end communicates with the back-end through HTTP requests, passing along authentication credentials (if the user is logged in) and retrieving map data either directly using the OpenStreetMaps API or through the back-end.

## System organization - back-end

### Database instance

The database is implemented with a structure of a **relational database**, and is realized with data tables with predefined schemas. Data is stored in them using SQL, specifically in the PostgreSQL database management system. The database instance is a PostgreSQL process configured using docker, hosted on the same machine as the rest of the back-end.

#### Main components of the database
  **Tables** - Data storage with a structured format <br>
  **Rows** - Individual entries of a table<br>
  **Columns** - Attributes of the data<br>
  **Primary keys** - Unique identifier for each record<br>
  **Foreign keys** - Linnks between tables to establish relationships<br>

### OAuth subsystem
Crisis Guard uses OAuth to support log-in, using 3rd party services to provide authentication credentials. The OAuth subsystem is an OAuth client sends requests to OAuth servers to fetch those credentials.<br>
Currently, only support for Google logins is planned, but this may extend to other services such as GitHub eventually.<br>
This subsystem is a part of the Spring application (see below)

### Notification subystem
Part of the Spring application (see below). Runs as a separate thread, checking every few seconds to see if there are new confirmed reports of a natural disaster. If there are, it fetches the users that are nearby the reports and sends them a push notification using Firebase API.

### REST server
A Java application using Spring, complete with repository classes that encapsulate CRUD operations on database relations and controller classes that serve as endpoints for HTTP requests.

## Notes

### MVC pattern

Crisis Guard uses Spring's model-view-controller pattern, in which the backend interfaces with the database directly (model), sends the data to the front-end to render (view) and uses REST endpoints to communicate (controller).<br><br>
![spring_mvc](https://github.com/user-attachments/assets/51f852a5-3848-41b7-914f-6c81662c6c68)

### 3rd party APIs

Crisis guard uses the following 3rd party APIs:
- **OAuth 2.0** - for authentication, in the front- and back-end
- **Firebase Cloud Messaging** - for sending browser notifications, in the back-end
- **OpenStreetMaps** - for displaying the map in the front end, and getting detailed map information in the back-end

### Core Components & Interactions

![image](https://github.com/user-attachments/assets/292548c9-85c9-4096-a310-d344f29726ac)

Description:
- The User Interface (UI) sends AJAX requests to the AJAX Subsystem, which communicates with the REST Server.
- The REST Server interacts with the Database for data operations (CRUD) and also integrates with Third-Party APIs (OAuth, Firebase, OpenStreetMap).
- The Database stores user and disaster report data.


### Main Subsystems and Their Connections

![image](https://github.com/user-attachments/assets/bdc05cc4-2f93-4d6b-93f2-fb8632bd0e28)

Description:
- Authentication handles login via OAuth.
- User Management manages user data.
- Notification Process sends alerts via Firebase based on the disaster information in the Database.
- Database stores all data related to reports, users, and other system information.


### Data Flow Between Components

![image](https://github.com/user-attachments/assets/0221448d-6401-485f-bf7c-79e9aa249d57)

Description:
- User Interface sends AJAX requests to the REST Server for data (e.g., reports, login).
- The REST Server communicates with the Database to retrieve or update disaster reports and user data.
- If a new disaster is confirmed, the Notification Process checks the Database and sends alerts via Firebase to relevant users.
- Third-Party APIs (e.g., OpenStreetMap for maps and Firebase for notifications) assist in sending notifications and providing map data.