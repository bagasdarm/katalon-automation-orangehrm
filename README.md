# katalon-automation-orangehrm
Automated UI Testing portfolio for OrangeHRM (Enterprise HR Management) website using Katalon Studio.

# OrangeHRM - UI Automation Testing

### Project Overview
This repository contains an automated UI testing project for **OrangeHRM**, a widely used open-source HR management system that serves as an excellent platform for testing complex enterprise web applications. The automation scripts are built to verify the core functionalities of the web application, particularly focusing on user authentication and the Personnel Information Management (PIM) module.

### Tools & Technology
- **Automation Tool:** Katalon Studio
- **Language:** Groovy / Java
- **Target Application:** Web Browser (opensource-demo.orangehrmlive.com)

### Test Documentation
The detailed manual Test Cases and Test Scenarios used as the foundation for this automation project can be accessed here:
- **[View Test Cases Document Here](LINK_DOKUMEN_TEST_CASE_KAMU_DI_SINI)**

*(You can also find the exported PDF/Excel version of the test cases in the `Docs` folder of this repository).*

### Automated Scenarios Covered
This automation project covers the following critical flows:
1. **Authentication (Login):**
   - Successful login with valid Admin credentials.
   - Failed login with invalid credentials and empty fields.
2. **PIM (Personnel Information Management) Module:**
   - **Create:** Adding a new employee record.
   - **Read:** Searching for an employee using various filters (Name, ID).
   - **Update:** Modifying an existing employee's details.
   - **Delete:** Removing an employee record from the system.

### How to Run This Project
1. Clone this repository to your local machine:
   `git clone https://github.com/bagasdarm/katalon-automation-orangehrm.git`
2. Open **Katalon Studio**.
3. Click on `File > Open Project` and select the cloned folder.
4. Open the `Test Suites` folder and execute the desired test suite.
5. Select your preferred browser (Chrome/Firefox) to run the test.

---
*This project is part of my Software Quality Assurance portfolio.*
