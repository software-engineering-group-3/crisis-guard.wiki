## Functional Requirements  

**User Roles and Permissions:**    

1. **Unsigned Users:**    
   - **Report Incidents:** Submit disaster details (type, location, description, photos, coordinates, etc.) without an account.  
   - **Access to Map:** View the map with pins indicating reports, resources, and shelters.   

2. **Citizens:**  
   - **OAuth 2.0 Login:** Sign up and log in using Google.  
   - **Report Incidents:** Submit disaster details (type, location, description, photos, coordinates, etc.). 
   - **Track Report Status:** Monitor status updates (e.g., Submitted, In Progress, Resolved).   
   - **Push Notifications:** System sends push notifications through Firebase Cloud Messaging for signed-in users.   
   - **Email Messages:** System sends email alerts to users.   
   - **Access to Map:** View the map with pins indicating reports, resources, and shelters.   

3. **Authorities:**   
   - **OAuth 2.0 Login:** Log in with Google for secure, role-based access.   
   - **Incident Management:** Approve/reject reports, categorize, prioritize, and link similar incidents.   
   - **Issue Alerts:** Send safety warnings and resource updates to citizens.   
   - **Data and Reporting:** Dashboard with incident stats and export data.   
   - **Resource Allocation:** Manage and coordinate resources with humanitarian organizations.   
   - **Access to Map:** View the map with pins indicating reports, resources, and shelters.   

4. **Humanitarian Organizations:** 
   - **OAuth 2.0 Login:** Register and log in with Google for role-specific access.   
   - **View Needs:** Access reports indicating citizens’ specific needs (shelter, food, medical assistance).   
   - **Resource Tracking:** Update availability of resources (e.g., Available, Full, Out of Stock).   
   - **Coordination:** Collaborate with authorities on response actions, add resources, and monitor incident areas.   
   - **Shelters:** Add information about shelters.   
   - **Access to Map:** View the map with pins indicating reports, resources, and shelters.