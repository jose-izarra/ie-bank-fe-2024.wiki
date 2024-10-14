# Design Document

## Introduction

Provide a brief overview of the project, the purpose of the application, and the intended audience.

The *IE Bank Account Management System* is a web application designed to help users manage bank accounts online. This project is part of IE Bank Corp.’s initiative to modernize its banking services, offering a user-friendly platform for creating, viewing, and managing bank accounts. The system includes a Vue.js frontend and a Flask backend hosted on Azure.

- **Features**:
  - Home page accessible at the root URL.
  - Functionality for creating, viewing, and deleting bank accounts.
  - Ability to specify the country associated with a bank account.
  - Scalable infrastructure using Azure for UAT and production environments.

- **Objectives**:
  - Provide a secure, intuitive interface for managing bank accounts.
  - Deploy a UAT environment to facilitate testing of new features before production release.
  - Monitor application performance and errors with Azure Application Insights.

- **Software Type Decision**:
  The software is developed as a cloud-based web application, enabling flexibility, scalability, and centralized management of resources through Azure.

## Assumptions and Constraints

### Assumptions

1. The application will be deployed and managed using Azure, with support for both UAT and production environments.
2. Necessary personnel, including developers and testers, are available to ensure successful development and deployment.
3. Required hardware and network resources on Azure are consistently available.
4. Azure Application Insights will be available for monitoring and logging purposes.

### Constraints

1. **Standards**: Must comply with industry standards for financial data protection and encryption (e.g., PCI-DSS).
2. **Schedule**: The project timeline aligns with corporate release schedules, requiring UAT testing to be completed within one month.
3. **Budget**: The project must stay within the allocated budget for cloud resources on Azure.
4. **Programming Languages**: Backend in Python (Flask) and frontend in JavaScript (Vue.js).
5. **Development Tools**: GitHub for version control, GitHub Actions for CI/CD, and Azure Bicep for infrastructure as code.
6. **Security**: Must meet corporate security policies and protect sensitive customer data, including encryption for data in transit and at rest.
7. **Policy and Regulation**: Must comply with applicable regulations for data handling and privacy, including GDPR.

## General System Description

### System Context

The application consists of three main components:

- **Frontend (Vue.js)**: Provides an interface for users to interact with the banking services, including account creation, deletion, and display, accessible via a home page at the root URL.
- **Backend (Flask)**: Manages API endpoints for bank account operations, including account creation with a new "country" field. Functional and unit tests ensure backend reliability.
- **Database (PostgreSQL on Azure)**: Stores account data, including new fields added for country information, ensuring secure and reliable data storage.
- **Server (Linux plan)**: Operating system used where the code will be hosted.

### Infrastructure Architecture Design

Development
![Dev architecture](./architecture_design_dev.png)

UAT
![UAT architecture](./architecture_design_uat.png)

Note: Both of my infrastructures will belong to an Azure subscription with its own ID under which we will create everything.

Note: Additionally, Github actions will be used to interact with Azure using its corresponding credentials, by pushing the code as infrastructure.

### Environments Design

1. **Local Development**:
   - Purpose: Development and testing by the IT department.
   - Components: Local instances of the Vue.js frontend, Flask backend, and a PostgreSQL database.

2. **Cloud Development**:
   - Purpose: Testing in an environment similar to production for real-world validation.
   - Components: Deployed frontend and backend on Azure App Service, connected to Azure Database for PostgreSQL.

3. **User Acceptance Testing (UAT)**:
   - Purpose: To allow business analysts and stakeholders to test features before production deployment.
   - Components: Full deployment on Azure App Service with a replica of the production database setup for secure, isolated testing.

### Release Strategy

- **Deployment Environments**:
  - Development deployments occur on pushes to any branch except `main`.
  - UAT deployments are triggered by merges into the `main` branch.
- **Branch-Based Workflow**: GitHub flow is used to manage code changes, with feature branches merged into `main` following successful testing.
- **Deployment Tools**: GitHub Actions for continuous integration and deployment, and Azure Bicep for infrastructure management.
- **Monitoring**: Available through the Azure portal for each of our resources.

## Functional Requirements

1. The system should display a home page at the root URL.
2. The system should allow users to create, view, and delete bank accounts.
3. The system should require users to input a "country" field when creating a bank account.
4. The system should securely store user data, including account details and country information.
5. The system should validate inputs to ensure data integrity.
6. The system should protect the main branch from force pushes.
7. The system should allow users to view a list of their accounts.
8. The system should support error handling for failed account operations.
9. The system should restrict access based on user roles.
10. The system should provide API endpoints for account creation, viewing, and deletion.
11. The system should encrypt data in transit and at rest.
12. The system should support automated testing for backend functions.
13. The system should log user actions for audit purposes.
14. The system should be tested locally before pushing to Github.
15. The system should be tested in a UAT environment before production.
16. The system should display error messages for invalid actions.
17. The system should notify users of successful account operations.
18. The system should automatically deploy code to UAT upon successful commit to `main`.
19. The system should adhere to corporate security standards and regulations.
20. The system should support rollbacks to previous versions if needed.

## Non-functional Requirements

### Security

1. The system shall enforce HTTPS for secure data transmission.
2. The system shall encrypt sensitive user data, including passwords.
3. Access to the backend API shall be restricted to authenticated users.
4. The system shall use Azure Application Insights to monitor and log security events.
5. User sessions shall expire after a period of inactivity.

### Availability and Reliability

1. The application shall have an availability target of 99.95%.
2. The system shall support scheduled maintenance outside business hours.
3. The system shall automatically recover from service failures.
4. The system shall handle up to 500 concurrent users.
5. The application shall notify administrators of downtime or service interruptions.

### Recoverability

1. Data backups shall be conducted hourly (ideally), with retention for 30 days.
2. The system shall support automated disaster recovery processes.
3. The system shall log recovery activities for audit purposes.
4. Data integrity checks shall verify the accuracy of backups daily.
5. Recovery times for critical failures shall not exceed 30 minutes.

### Business Continuity

1. The system shall support essential functions during minor service disruptions.
2. The application shall enable remote monitoring and support.
3. The system shall include contingency plans for Azure outages.
4. The system shall automatically failover to secondary services when needed.
5. Administrators shall receive real-time alerts for continuity issues.

### Cost Management

1. Azure resources shall be optimized for cost-efficiency.
2. Reserved instances shall be used where applicable to reduce costs.
3. Monthly reviews shall monitor costs to stay within budget.
4. The system shall support autoscaling to optimize resource use based on demand.
5. Resource usage shall be reviewed quarterly to identify cost-saving opportunities.

### System Maintenance and Support

1. Weekly reviews of logs shall identify potential maintenance issues.
2. Performance metrics shall be continuously monitored using Application Insights.
3. Hotfixes shall be applied to address urgent maintenance tasks.
4. A support plan shall address user issues within 24 hours.
5. Documentation shall be updated with each release to facilitate maintenance.

## Software Modelling

### Use Case and Sequential Model

**Use case diagram**
The User actor interacting with three use cases: create account, edit account, and delete bank account. This provides a visual representation of how the user will interact with different features of the system.

![use case diagram](./use_case_diagram.png)

**Sequential Model**
The User, Vue.js Frontend, Flask Backend, and PostgreSQL Database as the user enters account details, which are then validated, stored, and confirmed. This sequential flow illustrates how each component communicates to complete the account creation process.

![sequential model](./sequential_model.png)

### Entity Relationship Diagram

![er diagram](./er_diagram.png)

### Data Flow Diagram

![data flow diagra](./data_flow.drawio.png)

## Software Quality Assurance (SQA) Requirements

### Test Plan

- **Testing Approach**: Functional tests will cover account operations (create, view, delete), while non-functional tests address performance, security, and availability. Unit tests will validate backend logic, and integration tests will verify API interactions with the database.
- **Tests to be Performed**: Tests will cover input validation, account CRUD operations, role-based access control, and secure data handling. Non-functional tests will validate response times, uptime, and error handling under load. Test results will be linked to specific requirements for traceability.
