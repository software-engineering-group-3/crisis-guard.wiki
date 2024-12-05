# Software Engineering

## 2024/2025

# Crisis Guard

## Documentation

**Group:** Group 3  
**Leader:** Juraj Velimirović  
**Teacher:** izv. prof. dr. sc. Vlado Sruk  

---

## Project Assignment Description

Crisis Guard is a web application designed for crisis management. It offers secure login via OAuth 2.0 [[4]](https://oauth.net/2/) with Google and integrates with OpenStreetMap [[3]](https://www.openstreetmap.org/) to display pins indicating reports and resources. The application fetches information on green areas, shelters, and essential resources such as sandbags, food, and water.

### Key Features:
- **Disaster Reporting and Tracking:**
  - Submit Disaster Reports: Users can report incidents without needing an account, including details such as type, location, photos, and coordinates.
  - Map Integration: Interactive maps provide real-time visualization of disaster reports, resources, and shelter locations.
  - Status Monitoring: Registered users can track the status of their submitted reports, ensuring transparency and accountability.

- **Alerts and Notifications:**
  - Push Notifications: Immediate alerts through Firebase Cloud Messaging [[2]](https://firebase.google.com/docs/cloud-messaging) inform users of new disasters or relevant updates based on their location.
  - Email Notifications: Email alerts deliver timely information about critical incidents or resource availability.

- **Role-Specific Functionalities:**
 - Citizens:
    Submit reports, monitor status updates, and receive safety warnings.
 - Authorities:
    Approve, reject, and manage disaster reports.
    Categorize, prioritize, and link incidents for better incident management.
    Broadcast safety warnings and updates to citizens.
 - Humanitarian Organizations:
    Track resource needs and availability.
    Add or update shelter and resource information on the map.
    Coordinate resource allocation to disaster-affected areas.

- **Advanced Resource Management:**
  - Task Creation: Authorities can assign tasks to humanitarian organizations based on incident data and available resources.
  - Resource Availability Updates: Organizations can maintain real-time information on available resources like food, water, and medical supplies.
  - Dashboard View: Provides insights into resource allocation, pending requests, and fulfillment status.

- **Data Analysis and Reporting:**
  - Incident Statistics: Authorities access visualizations and exportable data to track trends and inform decision-making.
  - Needs Estimation: Analytical reports help humanitarian organizations assess citizen needs (e.g., shelter, medical assistance) based on disaster type 
    and location.

- **Database Management:**
  - Utilizes PostgreSQL for storing user data, reports, safety measures, and report locations.

### Purpose:
Humanitarian organizations can view information about citizens' needs, such as accommodation, food, or medical assistance. This enables them to plan and coordinate their activities effectively during crisis situations. The application allows adding information about available resources and aid actions, improving cooperation between humanitarian organizations and authorities to better coordinate relief efforts and optimize resources. Authorities have access to all submissions through the app. Editors can review, approve, or reject submissions, analyze situations, link similar reports, and suggest additional resources or measures. Authorities can also generate statistical reports that include the number of reports, types of disasters, and the effectiveness of crisis responses.

### Similar Projects:
Similar projects to CrisisGuard include platforms like Ushahidi [[1]](https://www.ushahidi.com/), a crowdsourcing tool used to map crisis reports during events like natural disasters and political unrest, and Sahana Eden [[5]](https://sahanafoundation.org/eden/), an open-source disaster management system providing tools for tracking resources, managing shelters, and coordinating humanitarian efforts. Additionally, government-led systems like FEMA’s Disaster Information Management System (DIMS) in the U.S. and the Humanitarian Data Exchange (HDX) by the UN Office for the Coordination of Humanitarian Affairs (OCHA) showcase how technology aids in disaster preparedness and response. These platforms emphasize data-driven decision-making, community involvement, and efficient resource allocation—similar principles that drive CrisisGuard’s design.
### References:

1. Ushahidi, “Crisis Crowdsourcing,”. Available: [https://www.ushahidi.com/](https://www.ushahidi.com/).
2. Firebase, “Cloud Messaging,”. Available: [https://firebase.google.com/docs/cloud-messaging](https://firebase.google.com/docs/cloud-messaging).
3. OpenStreetMap Foundation, “About OpenStreetMap,”. Available: [https://www.openstreetmap.org/](https://www.openstreetmap.org/).
4. OAuth, “Introduction to OAuth,”. Available: [https://oauth.net/2/](https://oauth.net/2/).
5. Sahana Foundation, “Sahana Eden - Disaster Management System,”. Available: [https://sahanafoundation.org/eden/](https://sahanafoundation.org/eden/).

## Project Scope
CrisisGuard is designed to function as a comprehensive disaster management system that bridges communication gaps among citizens, authorities, and humanitarian organizations. By integrating advanced reporting tools, notifications, and resource management features, it facilitates efficient disaster response and recovery operations.