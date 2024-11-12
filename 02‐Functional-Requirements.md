## Functional Requirements  

| Requirement ID | Description                                                                                         | Priority | Acceptance criteria                                                                                              |
|----------------|-----------------------------------------------------------------------------------------------------|----------|------------------------------------------------------------------------------------------------------------------|
| F-001          | Submit disaster details (type, location, description, photos, coordinates, etc.) without an account | High     | Any user can create a new disaster report with details about the disaster.                                       |
| F-002          | View the map with pins indicating reports, resources, and shelters                                  | High     | Any user can access the interactive map and see pins                                                             |
| F-003          | OAuth Login/Signup                                                                                  | High     | Any user can use 3rd party accounts to sign up or login to CrisisGuard                                           |
| F-004          | Monitor status updates (e.g., Submitted, In Progress, Resolved).                                    | Medium   | Signed-in users that submitted a report can view the report's status                                             |
| F-005          | Push notifications through Firebase Cloud Messaging                                                 | High     | Signed-in users receive a push notification when a relevant disaster is reported                                 |
| F-006          | Email alerts to users                                                                               | Medium   | Signed-in users receive an email when a relevant disaster is reported                                            |
| F-007          | Authorities can approve/reject reports, categorize, prioritize, and link similar incidents          | High     | Authorities can select a report and choose to confirm and reject it, as well as to add additional details to it  |
| F-008          | Send safety warnings and resource updates to citizens                                               | High     | Authorities can manually send a safety warning to all relevant signed-in users                                   |
| F-009          | Dashboard with incident stats and export data.                                                      | Medium   | Authorities can access statistics about disasters and export it in one or more formats.                          |
| F-010          | Create and assign tasks to humanitarian organizations based on their available resources.            | Medium   | Send real-time requests to organizations for specific resources (e.g., food, water, medical supplies) based on incident data.               |
| F-011          | Track the status of resource requests (e.g., Pending, In Progress, Fulfilled) | Medium | View a dashboard showing the availability, allocation, and deployment of resources by each organization. |
| F-012          | Access reports indicating citizens’ specific needs (shelter, food, medical assistance)              | Medium   | Humanitarian organizations can view estimates of needed resources based on the type and location of the disaster |
| F-013          | Update availability of resources (e.g., Available, Full, Out of Stock).                             | High     | Humanitarian organizations can set the amounts of specific resources they can provide                            |
| F-014          | Add information about shelters                                                                      | High     | Humanitarian organizations can manually add pins to the map indicating shelter locations                         |

**User Roles and Permissions:** 

1. **Unsigned Users:**    
   - F-001
   - F-002

2. **Citizens:**  
   - all of the above
   - F-003
   - F-004
   - F-005
   - F-006

3. **Authorities:**   
   - all of the above
   - F-008
   - F-009
   - F-010
   - F-011
   - F-012

4. **Humanitarian Organizations:** 
   - all of the above
   - F-013
   - F-014