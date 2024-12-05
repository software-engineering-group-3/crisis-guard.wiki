# **Use case diagrams**

### Diagram 1(UC1, UC2, UC3)
![useCaseDiag1](https://github.com/user-attachments/assets/3ebac2da-6e3c-4627-bb39-9a8cb908dced)
### Diagram 2(UC1, UC10, UC16)
![UseCaseDiag2](https://github.com/user-attachments/assets/d137f635-d08b-4892-93bb-26c28b885f0a)
### Diagram 3(UC3)
![gotova1](https://github.com/user-attachments/assets/1830e178-18f6-447a-a4af-df5c23f2023d)
### Citizen Interactions(UC5, UC13, UC16)
![1000025151](https://github.com/user-attachments/assets/a4f6837d-1353-47e1-abe0-0cbcde40cd86)



# **Sequence diagrams**
### User login
![1000025156](https://github.com/user-attachments/assets/c8d2aa24-5966-4798-95f3-c2792c7a120b)
### Fetching map data
![SeqDiag1](https://github.com/user-attachments/assets/67249500-5a40-49d4-bdfa-0994f6fcd03a)
### Push notification system and message delivery
<img width="528" alt="sequence_push_n" src="https://github.com/user-attachments/assets/c60fe3a4-5aea-4a14-884c-4951e310993c">


# Database diagram

![Flowcharts (3)](https://github.com/user-attachments/assets/937a7035-938a-4a07-9eea-c8f4952a3ada)

# Database diagram description
![New Microsoft Word Document_page-0001](https://github.com/user-attachments/assets/ae90be1e-2dcd-4998-bd06-f4beddb90dd3)
![New Microsoft Word Document_page-0002](https://github.com/user-attachments/assets/b78d9e5a-2446-4ce4-8321-b2d3ed4aab36)
![New Microsoft Word Document_page-0003](https://github.com/user-attachments/assets/ceb24256-0dd0-4784-b71d-cf8c427f07b7)


# Class diagram

![1000025164](https://github.com/user-attachments/assets/80461982-4fe7-4117-9334-0568795c01cf)

# Class Diagram Description

This class diagram represents the architecture and functionalities of the CrisisGuard application, a disaster management system designed for effective crisis response.

## Overview

### Core Classes
1. **HumanitarianOrganization**
   - Attributes:
     - `name`: Name of the organization.
   - Methods:
     - `addResource()`: Add resources available to the organization.
     - `trackResource()`: View the status of available and allocated resources.
     - `coordinateResource()`: Coordinate resource distribution.
     - `submitReport()`: Submit reports to authorities.

2. **User**
   - Attributes:
     - `name`, `surname`, `phone`, `email`: Basic user information.
   - Methods:
     - `login()`: Authenticate using OAuth 2.0.
     - `submitReport()`: Submit a disaster report.
     - `trackStatus()`: Monitor the status of submitted reports.

3. **Authority**
   - Attributes:
     - `name`: Name of the authority.
   - Methods:
     - `approveReport()`: Approve disaster reports.
     - `generateStatistics()`: Analyze disaster data.
     - `submitReport()`: Create or modify disaster reports.

4. **Report**
   - Attributes:
     - `severity`: Severity of the disaster (e.g., 1-5).
     - `description`: Details of the incident.
     - `photo`: Evidence of the disaster.
   - Methods:
     - `submitReport()`: Interface implementation for report submission.
     - `updateStatus()`: Modify the status of a report.
     - `deleteReport()`: Remove a report from the system.

5. **Disaster**
   - Attributes:
     - `timeStart`, `timeEnd`: Start and end times of the disaster.
     - `severity`: Severity rating of the disaster.
     - `areaSize`: Affected area in square kilometers.
     - `type`: Disaster type (enum).
   - Methods:
     - `createDisaster()`: Record a new disaster event.
     - `updateDisaster()`: Modify existing disaster data.

6. **ResourceManagement**
   - Attributes:
     - `name`, `status`, `type`, `quantity`: Resource details.
   - Methods:
     - `allocateResources()`: Allocate resources based on disaster needs.

7. **Notification**
   - Attributes:
     - `type`: Type of notification (e.g., email, push).
   - Methods:
     - `sendNotification()`: Notify users about disasters and updates.

8. **Place**
   - Attributes:
     - `coords`: Geographic coordinates.
     - `description`: Details about the location.
   - Methods:
     - `updatePlaceDetails()`: Modify place data.

### Interfaces
1. **Reportable**
   - Method: `submitReport()`: Common method for submitting reports.
2. **Notifiable**
   - Method: `sendNotification()`: Common method for sending notifications.

### Enums
1. **ResourceType**
   - Values: `FOOD`, `WATER`, `SHELTER`, `MEDICAL_SUPPLIES`
2. **DisasterType**
   - Values: `FIRE`, `FLOOD`, `EARTHQUAKE`, `OTHER`

### Map Integration
- **Map Interface**
  - Methods:
    - `addPin()`: Add pins to the map.
    - `viewMap()`: Fetch and display the map.

---

## Diagram Highlights

### Relationships
- `User` submits `Report`.
- `Authority` approves or rejects `Report`.
- `Disaster` and `ResourceManagement` are linked through `DisasterType` and `ResourceType` enums.
- `Notification` enables flexible alerting mechanisms for `User` and `Authority`.

### Key Features
- **Reusability**: Interfaces like `Reportable` ensure consistent report management across classes.
- **Extensibility**: Enumerations allow seamless addition of new disaster or resource types.
- **Real-time Integration**: The `Map` interface facilitates real-time disaster tracking.


