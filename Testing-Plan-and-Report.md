# 6. Testing Plan and Report

## 6.1 Unit Testing
The Debugging Demons team utilizes **Jest** as the primary tool for conducting unit testing. Unit testing focuses on validating the core business logic of the application independently of the UI.

* **Relevant Units to Test**: We prioritize testing critical algorithms such as shortest-path calculations for indoor navigation and time-aware logic for the Concordia Shuttle Service.
* **Non-Unit Testable Components**: UI components and complex user journeys that require interaction with the mobile environment are tested using **React Native Testing Library (RNTL)** for component verification and **Maestro** for End-to-End flows.

### Sprint Unit Test Report
| Sprint | Passed | Failed | Skipped | Total |
| :--- | :--- | :--- | :--- | :--- |
| **Sprint 1** | (Pending) | (Pending) | (Pending) | (Pending) |

---

## 6.2 Test Code Coverage
To ensure high software quality, we use automated tools to compute comprehensive coverage reports. These reports include:

* **Statement/Line Coverage**: The percentage of executed source code lines.
* **Branch Coverage**: Verification that all decision points (if/else) in the logic have been executed.
* **Function/Method Coverage**: Verification that every defined function is called during testing.

[Image of a code coverage report showing statement branch and function percentages]

---

## 6.3 Acceptance Testing
Every feature underwent formal verification through specific "acceptance test" issues in GitHub.

* **Process**: Each issue clearly describes the acceptance criteria; these are demonstrated step-by-step to the product owner during feature demos.
* **Sign-off**: If satisfied, the product owner signs off by commenting on the issue; otherwise, they provide feedback for required changes.
* **Results**: Verified acceptance tests for the current release can be viewed via the following filtered link:
