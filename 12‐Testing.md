### Testing in Crisis Guard
Testing is an essential phase of software development, ensuring the functionality, reliability, and correctness of the application. The testing strategy for Crisis Guard involved unit testing, integration testing, and controller-level testing to verify the system's core components and interactions. Below is a detailed description of the tests performed:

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

**Key Testing Practices**

-**Role-Based Access Control Verification:**
The CheckRole component was mocked to ensure controllers enforced role-based access control before executing actions.

-**Assertions and Verification:**
Tests employed assertions to verify expected outcomes and repository method invocations to ensure interactions occurred as intended.

**Conclusion**
The comprehensive testing of repositories, controllers, and role-based access controls confirms that Crisis Guard's core functionalities perform reliably under various conditions. These tests provide confidence in the system's robustness and ability to handle real-world scenarios effectively.