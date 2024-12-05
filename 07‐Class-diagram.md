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
