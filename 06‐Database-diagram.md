# Database diagram

![Flowcharts (3)](https://github.com/user-attachments/assets/937a7035-938a-4a07-9eea-c8f4952a3ada)

# Database Description

## Entities and Attributes

### 1. COUNTRY
- **ISO** (varchar): Represents the unique ISO code for each country.

### 2. CITY
- **name** (varchar): Name of the city.
- **city_num** (int): A unique identifier for each city.
- **Relationships**:
  - Linked to `COUNTRY` via the city-country association.
  - Linked to `STREET` via the city-street association.

### 3. STREET
- **name** (varchar): Name of the street.
- **post_num** (int): Postal number of the street.
- **Relationships**:
  - Linked to `CITY`.

### 4. PLACE
- **coords** (varchar): Coordinates of the place.
- **Relationships**:
  - Linked to `TYPE_PLACE` to define its type.
  - Linked to `DESC_PLACE` for work-related details.

### 5. TYPE_PLACE
- **id** (int): A unique identifier for different types of places.

### 6. DESC_PLACE
- **work_start** (datetime): Start time of work at the place.
- **work_end** (datetime): End time of work at the place.
- **description** (varchar): Description of work performed.

### 7. DISASTER
- **time_start** (datetime): The start time of the disaster.
- **time_end** (datetime): The end time of the disaster.
- **severity** (int): Severity level of the disaster (e.g., scale of 1-10).
- **area_size** (int): Affected area size (in square kilometers).
- **Relationships**:
  - Linked to `TYPE_DISASTER` to classify disaster types.
  - Linked to `NEED` for resources required in response.

### 8. TYPE_DISASTER
- **id** (varchar): Unique identifier for the type of disaster (e.g., flood, earthquake, etc.).

### 9. NEED
- **resource** (varchar): Resource required to address the disaster.

### 10. ACTION
- **name** (varchar): The name of the action taken (e.g., evacuation, relief).
- **text** (varchar): Description of the action.

### 11. USER
- **name** (varchar): First name of the user.
- **surname** (varchar): Surname of the user.
- **phone** (varchar): Contact number of the user.
- **email** (varchar): Email address of the user.
- **urs_id** (int): A reference to the user type.
- **Relationships**:
  - Linked to `TYPE_USER`.

### 12. TYPE_USER
- **id** (int): A unique identifier for user types (e.g., responder, administrator).

### 13. REPORT
- **severity** (int): Severity rating given in the report.
- **description** (varchar): Textual description of the report.
- **photo** (varchar): Link or reference to the photo associated with the report.

### 14. EQUIPMENT
- **name** (varchar): Name of the equipment used or required.

---

## Relationships Overview

1. **COUNTRY → CITY**: A country can have multiple cities.
2. **CITY → STREET**: A city can have multiple streets.
3. **TYPE_PLACE → PLACE → DESC_PLACE**: Places are categorized by type and linked to detailed work descriptions.
4. **DISASTER → TYPE_DISASTER**: Disasters are classified by their type.
5. **DISASTER → NEED**: Disasters specify required resources.
6. **USER → TYPE_USER**: Users are categorized by their role.
7. **REPORT → DISASTER**: Reports are associated with disasters.
8. **PLACE → EQUIPMENT**: Equipment is linked to specific locations.

---

## Use Cases

1. **Tracking Disasters**: Monitor disasters with details on their type, severity, duration, and affected areas.
2. **Resource Management**: Record required resources (e.g., equipment, personnel) for disaster response.
3. **User Management**: Manage users involved in the system, categorized by their roles.
4. **Reporting**: Enable reports to be linked to specific disasters, including images and descriptions.
5. **Geographic Organization**: Organize locations hierarchically (`COUNTRY → CITY → STREET → PLACE`).
