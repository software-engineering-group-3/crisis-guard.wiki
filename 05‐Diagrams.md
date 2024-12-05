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

Entities and Attributes
1. COUNTRY
ISO (varchar): Represents the unique ISO code for each country.
2. CITY
name (varchar): Name of the city.
city_num (int): A unique identifier for each city.
Relationships:
Linked to COUNTRY via the city-country association.
Linked to STREET via the city-street association.
3. STREET
name (varchar): Name of the street.
post_num (int): Postal number of the street.
Relationships:
Linked to CITY.
4. PLACE
coords (varchar): Coordinates of the place.
Relationships:
Linked to TYPE_PLACE to define its type.
Linked to DESC_PLACE for work-related details.
5. TYPE_PLACE
id (int): A unique identifier for different types of places.
6. DESC_PLACE
work_start (datetime): Start time of work at the place.
work_end (datetime): End time of work at the place.
description (varchar): Description of work performed.
7. DISASTER
time_start (datetime): The start time of the disaster.
time_end (datetime): The end time of the disaster.
severity (int): Severity level of the disaster (e.g., scale of 1-10).
area_size (int): Affected area size (in square kilometers).
Relationships:
Linked to TYPE_DISASTER to classify disaster types.
Linked to NEED for resources required in response.
8. TYPE_DISASTER
id (varchar): Unique identifier for the type of disaster (e.g., flood, earthquake, etc.).
9. NEED
resource (varchar): Resource required to address the disaster.
10. ACTION
name (varchar): The name of the action taken (e.g., evacuation, relief).
text (varchar): Description of the action.
11. USER
name (varchar): First name of the user.
surname (varchar): Surname of the user.
phone (varchar): Contact number of the user.
email (varchar): Email address of the user.
urs_id (int): A reference to the user type.
Relationships:
Linked to TYPE_USER.
12. TYPE_USER
id (int): A unique identifier for user types (e.g., responder, administrator).
13. REPORT
severity (int): Severity rating given in the report.
description (varchar): Textual description of the report.
photo (varchar): Link or reference to the photo associated with the report.
14. EQUIPMENT
name (varchar): Name of the equipment used or required.
Relationships Overview
COUNTRY → CITY: A country can have multiple cities.
CITY → STREET: A city can have multiple streets.
TYPE_PLACE → PLACE → DESC_PLACE: Places are categorized by type and linked to detailed work descriptions.
DISASTER → TYPE_DISASTER: Disasters are classified by their type.
DISASTER → NEED: Disasters specify required resources.
USER → TYPE_USER: Users are categorized by their role.
REPORT → DISASTER: Reports are associated with disasters.
PLACE → EQUIPMENT: Equipment is linked to specific locations.
Use Cases
Tracking Disasters: Monitor disasters with details on their type, severity, duration, and affected areas.
Resource Management: Record required resources (e.g., equipment, personnel) for disaster response.
User Management: Manage users involved in the system, categorized by their roles.
Reporting: Enable reports to be linked to specific disasters, including images and descriptions.
Geographic Organization: Organize locations hierarchically (country → city → street → place).

# Class diagram

![UML class (4)](https://github.com/user-attachments/assets/e3605116-7db0-4287-b0e7-214695cc3626)

