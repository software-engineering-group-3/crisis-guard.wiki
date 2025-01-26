### Testing in Crisis Guard
Testing is an essential phase of software development, ensuring the functionality, reliability, and correctness of the application. The testing strategy for Crisis Guard involved unit testing, integration testing, and controller-level testing to verify the system's core components and interactions. Below is a detailed description of the tests performed:

## Unit tests

**1. Report Repository Tests**

The ReportRepository class handles database interactions for managing report data. The following tests were conducted:

-**Conversion of Database Model to Application Model**
This test validates that database rows are correctly converted into the application model (Report). Mocked data representing a database record was used, and the output was compared with the expected Report object.

- **Result:**
 The conversion logic accurately mapped database fields to the application model.

-**Fetching Reports by User ID**
This test ensures that the repository can retrieve multiple reports associated with a specific user. The query interaction with the JDBC client was mocked, and the returned list of Report objects was verified against the expected data.

- **Result:**
 The query successfully returned the correct number of reports with accurate details.


**2. Place Controller Tests**
The PlaceController class manages Place-related operations. The following functionalities were tested:

-**Updating an Existing Place**
This test verifies that the controller checks for the existence of a Place before performing updates. Mocked repository interactions ensured that only valid places were updated.

- **Result:**
The update logic executed correctly, and the repository interaction was verified.

-**Deleting a Place**
The controller's ability to delete an existing Place was tested by mocking the repository methods. The test ensured that only valid entries were deleted based on their coordinates.

- **Result:**
The deletePlace method correctly removed the specified place and interacted with the repository as expected.


**3. Report Controller Tests**
The ReportController handles report-related API endpoints. The following aspects were tested:

-**Adding a New Report**
This test validated that the controller successfully adds new reports to the repository. Checks for user roles and duplicate reports were mocked to ensure proper behavior.

- **Result:**
The new report was added to the repository after passing all preconditions.

-**Retrieving Existing Reports**
The ability to fetch a report by its attributes (e.g., user ID, date, location) was tested. The repository interaction was mocked to return a predefined report object.

- **Result:**
The controller correctly returned the expected report.

-**Handling Non-Existent Reports**
This test evaluated the controller's response when a report does not exist. It simulated a 404 error and ensured that the exception message was appropriate.

- **Result:**
The controller correctly threw a 404 NOT_FOUND error when attempting to retrieve a non-existent report.

-**Source Code** available in the backend part of our main branch.

## System Tests

**1. User Login Test**
Testing is a User able to login in ways specified in the Non-functional requirements. Testing was done using Selenium.

- **Result:** 
The test was unsuccessful at first, due to issues with connecting OAuth 2.0 with the system. This was later resolved.

**2. User report creation**
Testing is a User able to create a report with the prespecified necessary info. Testing was done using Selenium.

- **Result:** 
The test was successful. Users are proven to be able to create reports, provided they enter the information necessary for a report, which was defined in the project documentation.

**3. User report viewing**
Testing if a User is able to see an already reported incident on our WebApp's map. Testing was done using Selenium.

- **Result:** 
The test was successful. Users are proven to be able to view reports and data provided with these reports.

## Conclusion

The testing phase for Crisis Guard employed a comprehensive strategy involving unit tests, integration tests, and system-level tests to ensure the application's functionality, reliability, and robustness. Using JUnit and Mockito for unit and integration tests and Selenium for system tests, we thoroughly verified core components, API endpoints, and user interactions.

Unit tests, focusing on the ReportRepository, PlaceController, and ReportController, demonstrated the correctness of database interactions, logical validations, and controller functionalities. All unit tests passed, confirming the accuracy of the conversion logic, query responses, and proper handling of edge cases like non-existent reports.

System tests evaluated end-to-end workflows such as user login, report creation, and report viewing. While the initial login test uncovered issues related to OAuth 2.0 integration, prompt resolution ensured successful test completion. Tests for report creation and viewing confirmed the application's ability to handle user interactions as per the specified functional requirements.

In summary, the rigorous testing approach validated the application's key functionalities and highlighted areas for improvement during early stages. With all identified issues resolved, Crisis Guard is well-prepared to deliver a reliable and user-friendly experience.
