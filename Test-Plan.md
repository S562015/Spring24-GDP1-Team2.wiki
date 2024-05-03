# Test Plan

## TalentHunt

## Last updated: 05/02/2024

----

### Introduction

**Purpose of the Document:**

The purpose of this test plan document is to outline the strategy and approach for testing the TalentHunt job search application. It serves as a comprehensive guide for the testing process, detailing the objectives, scope, resources, and methodologies to be employed throughout the testing phases. By documenting the test plan, all stakeholders involved in the project, including developers, testers, project managers, and clients, gain clarity on the testing objectives and procedures.

**Summary of the Goals of the Test Plan:**

The primary goals of the test plan for the TalentHunt job search application are as follows:

1. To ensure the functionality and usability of all features and components of the application.
2. To identify and address any defects or issues that may arise during testing, ensuring a high-quality user experience.
3. To verify compliance with specified requirements and user expectations.
4. To assess the security and integrity of the application's data and infrastructure.
5. To provide confidence to stakeholders regarding the application's readiness for deployment and use.

**Constraints:**

While conducting testing for the TalentHunt application, the following constraints should be taken into consideration:

*Time constraints:* Testing activities must be completed within a specified timeframe to align with project deadlines and release schedules.

*Scope constraints:* The scope of testing may be limited by factors such as available features, integration dependencies, and compatibility requirements with external systems.

*Regulatory constraints:* Compliance with relevant regulations and standards, such as data privacy laws and industry-specific guidelines, may impose constraints on testing activities and methodologies.

### References

* [Project description/summary/charter](https://github.com/S562015/Spring24-GDP1-Team2/wiki/Project-Charter)
* [Functional Requirements Documentation](https://github.com/S562015/Spring24-GDP1-Team2/wiki/Functional-Requirements-(Iteration-2))

### Features

#### To be tested

| Feature description   | List of functional requirements |
| --------------------- | ------------------------------- |
| Aspirant Login        | FR 1.1, 1.2                     |
| Employer Login        | FR 2.1, 2.2                     |



#### Not to be tested

| Feature description  | List of functional requirements | Rationale                                                         |
| -------------------- | ------------------------------- | ----------------------------------------------------------------- |
| Application Tracking | FR 7.1                          | Cannot be automatically verified, need manual testing             |
| Resume upload        | FR 8.1                          | file Cannot be uploaded automatically, requires user verification |


### Approach

* Manual Testing
* Automation Testing

#### Tools

* Selenium Automation


#### Aspirant Login

| Requirement | Test Case Description | Test Type     | Person Responsible | Completed |
| ----------- | --------------------- | ------------- | ------------------ | --------- |
| FR 1.1      | Aspirant Registration | Unit          |                    |           |
| FR 1.1      | Aspirant Registration | UI (selenium) |                    |           |
| FR 1.2      | Aspirant Login        | Unit          |                    |           |
| FR 1.2      | Aspirant Login        | UI (selenium) |                    |           |

#### Employer Login

| Requirement | Test Case Description | Test Type     | Person Responsible | Completed |
| ----------- | --------------------- | ------------- | ------------------ | --------- |
| FR 2.1      | Employer Registration | Unit          |                    |           |
| FR 2.1      | Employer Registration | UI (selenium) |                    |           |
| FR 2.2      | Employer Login        | Unit          |                    |           |
| FR 2.2      | Employer Login        | UI (selenium) |                    |           |

### Test Deliverables
