### Use Cases

**Use Case UC1: View Map and Reports**  
- **Actor:** Regular User  
- **Goal:** View the map with pins indicating reports and resources.  
- **Preconditions:** None.  
- **Basic Flow:**
  1. User opens the application.
  2. System displays a map using OpenStreetMap.
  3. Pins representing reports and resources are visible.  
- **Postconditions:** User can view details by clicking on pins.

**Use Case UC2: Report an Incident**
- **Actor:** Unsigned User or Citizen
- **Goal:**: Submit details about a disaster incident.
- **Preconditions:** User is on the application's reporting page.
- **Basic Flow:**
   1. User navigates to the "Report Incident" section.
   2. User selects the type of disaster from a predefined list.
   3. User enters the location manually or via geolocation.
   4. User provides a description and uploads any relevant photos.
   5. User submits the report.
   6. System acknowledges receipt and provides a reference number.
- **Postconditions:** The incident report is stored in the database pending review.

**Use Case UC3: Sign Up and Log In via OAuth 2.0**
- **Actor:** Citizen, Authority, or Humanitarian Organization
- **Goal:** Securely log in to the application using Google OAuth 2.0.
- **Preconditions:** User has a valid Google account.
- **Basic Flow:**
   1. User clicks on "Sign Up" or "Log In" with Google.
   2. System redirects to Google's OAuth 2.0 authentication page.
   3. User enters Google credentials and grants necessary permissions.
   4. System authenticates the user and retrieves profile information.
   5. User is redirected back to the application with appropriate role access.
- **Postconditions:** User is logged in and can access role-specific features.

**Use Case UC4: Track Report Status**
- **Actor:** Citizen
- **Goal:** Monitor the status of submitted incident reports.
- **Preconditions:** User is logged in and has submitted a report.
- **Basic Flow:**
   1. User navigates to the "My Reports" section.
   2. System displays a list of reports submitted by the user.
   3. User selects a report to view detailed status updates.
- **Postconditions:** User stays informed about the progress of their reports.

**Use Case UC5: Receive Push Notifications**
- **Actor:** Citizen
- **Goal:** Receive real-time alerts and updates via push notifications.
- **Preconditions:** User is logged in and has enabled notifications.
- **Basic Flow:**
   1. An incident update or safety alert is issued by authorities.
   2. System sends a push notification through Firebase Cloud Messaging.
   3. User receives the notification on their device.
- **Postconditions:** User is promptly informed about critical updates.

**Use Case UC6: Manage Incident Reports**
- **Actor:** Authority
- **Goal:** Review, approve, or reject submitted incident reports.
- **Preconditions:** Authority is logged in with appropriate permissions.
- **Basic Flow:**
   1. Authority accesses the "Incident Management" dashboard.
   2. System displays pending incident reports.
   3. Authority reviews the details and any attached media.
   4.Authority approves, rejects, or requests additional information.
   5. Authority categorizes and prioritizes the incident.
- **Postconditions:** Incident reports are updated, and actions are recorded.

**Use Case UC7: Issue Safety Alerts**
- **Actor:** Authority
- **Goal:** Send safety warnings and updates to citizens.
- **Preconditions:** Authority is logged in and has identified a critical situation.
- **Basic Flow:**
   1. Authority navigates to the "Alerts" section.
   2. Authority composes a new safety alert message.
   3. Authority selects the target area or audience.
   4. Authority sends the alert.
   5. System disseminates the alert via push notifications and email.
- **Postconditions:** Citizens receive timely safety information.

**Use Case UC8: Generate Statistical Reports**
- **Actor:** Authority
- **Goal:** Access analytics and generate reports on incidents and responses.
- **Preconditions:** Authority is logged in.
- **Basic Flow:**
   1. Authority accesses the "Analytics" dashboard.
   2. Authority selects parameters (date range, incident types).
   3. System generates visual charts and data summaries.
   4. Authority exports the report in the desired format (PDF, CSV).
- **Postconditions:** Authority obtains data to inform decision-making.

**Use Case UC9: Update Resource Availability**
- **Actor:** Humanitarian Organization
- **Goal:** Manage and update the status of resources like food and medical supplies.
- **Preconditions:** Organization is logged in with resource management permissions.
- **Basic Flow:**
   1. Organization accesses the "Resource Management" section.
   2. System displays current resource listings.
   3. Organization updates statuses (e.g., Available, Low Stock, Out of Stock).
   4. Organization adds new resources if applicable.
   5. System saves the updates and reflects changes on the map.
- **Postconditions:** Resource information is current and accurate for users.

**Use Case UC10: Add Shelter Information**
- **Actor:** Humanitarian Organization
- **Goal:** Provide details about available shelters.
- **Preconditions:** Organization is logged in.
- **Basic Flow:**
   1. Organization navigates to the "Shelters" section.
   2. Organization clicks on "Add New Shelter."
   3. Organization inputs shelter details (name, location, capacity, facilities).
   4. Organization submits the information.
   5. System validates and updates the map with the new shelter.
- **Postconditions:** Shelter becomes visible to users seeking accommodation.

**Use Case UC11: Coordinate Response Actions**
- **Actor:** Humanitarian Organization and Authority
- **Goal:** Collaborate on planning and executing crisis response efforts.
- **Preconditions:** Both parties are logged in.
- **Basic Flow:**
   1. Authority shares response plans or requests via the platform.
   2. Organization reviews and acknowledges tasks.
   3. Both parties communicate through the system's messaging feature.
   4. Organization updates task statuses upon completion.
- **Postconditions:** Improved coordination leads to efficient crisis management.

**Use Case UC12: Link Similar Incidents**
- **Actor:** Authority
- **Goal:** Group related incident reports to streamline management.
- **Preconditions:** Authority is reviewing incident reports.
- **Basic Flow:**
   1. Authority identifies reports with similar details.
   2. Authority selects multiple reports.
   3. Authority uses the "Link Reports" function.
   4. System creates a grouped incident cluster.
- **Postconditions:** Linked incidents are managed collectively.

**Use Case UC13: Receive Email Alerts**
- **Actor:** Citizen
- **Goal:** Get important updates via email.
- **Preconditions:** User has a registered email address and has opted in for emails.
- **Basic Flow:**
   1. System triggers an email alert based on new incidents or updates.
   2. Email is sent to the user's registered address.
   4. User opens the email to read the details.
- **Postconditions:** User stays informed even when not using the app.

**Use Case UC14: Access Resource Needs Reports**
- **Actor:** Humanitarian Organization
- **Goal:** View reports indicating citizens' specific needs.
- **Preconditions:** Organization is logged in.
- **Basic Flow:**
   1. Organization accesses the "Needs Reports" section.
   2. System displays reports filtered by type (shelter, food, medical).
   3. Organization reviews details to plan resource allocation.
- **Postconditions:** Organization can prioritize aid delivery based on actual needs.

**Use Case UC15: Update Personal Profile**
- **Actor:** Citizen, Authority, or Humanitarian Organization
- **Goal:** Manage personal or organizational profile information.
- **Preconditions:** User is logged in.
- **Basic Flow:**
   1. User navigates to "Profile Settings."
   2. User updates information such as contact details or notification preferences.
   3. User saves changes.
   4. System confirms and updates the profile.
- **Postconditions:** User's profile information is current.

**Use Case UC16: Search and Filter Map Data**
- **Actor:** Unsigned User or Citizen
- **Goal:** Find specific reports or resources on the map using search and filters.
- **Preconditions:** User is viewing the map.
- **Basic Flow:**
   1. User enters keywords into the search bar or selects filters (e.g., disaster type).
   2. System updates the map to show only relevant pins.
   3. User clicks on pins for more information.
- **Postconditions:** User efficiently locates desired information.

**Use Case UC17: Export Data**
- **Actor:** Authority or Humanitarian Organization
- **Goal:** Export incident or resource data for offline analysis.
- **Preconditions:** User is logged in with appropriate permissions.
- **Basic Flow:**
   1. User navigates to the "Data Export" section.
   2. User selects data categories and formats.
   3. User initiates the export process.
   4. System compiles and provides the data file for download.
- **Postconditions:** User obtains data for external use.

**Use Case UC18: Provide Feedback or Suggestions**
- **Actor:** Citizen
- **Goal:** Submit feedback about the application or suggest improvements.
- **Preconditions:** User is using the application.
- **Basic Flow:**
   1. User accesses the "Feedback" section.
   2. User fills out the feedback form with comments or suggestions.
   3. User submits the form.
   4. System acknowledges receipt.
- **Postconditions:** Feedback is recorded for review by the development team.

**Use Case UC19: System Maintenance Notifications**
- **Actor:** System
- **Goal:** Notify users about scheduled maintenance or downtime.
- **Preconditions:** Maintenance is scheduled.
- **Basic Flow:**
   1. System schedules a notification to be sent.
   2. Users receive an alert via push notification or email.
- **Postconditions:** Users are informed to anticipate service interruptions.

**Use Case UC20: Emergency Contact Integration**
- **Actor:** Citizen
- **Goal:** Access or update emergency contact information.
- **Preconditions:** User is logged in.
- **Basic Flow:**
   1. User navigates to the "Emergency Contacts" section.
   2. User views or edits contact details.
   3. User saves any updates.
- **Postconditions:** Emergency contacts are available for quick reference during crises.