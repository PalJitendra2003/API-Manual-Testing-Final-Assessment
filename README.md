# API-Manual-Testing-Final-Assessment
End-to-end Manual API Testing project using Postman, covering functional and security testing.

# API Manual Testing – Final Assessment

## Project Overview
This project demonstrates end-to-end Manual API Testing using Postman. It covers API functionality, request and response validation, input validation, authentication, authorization, and selected security scenarios.

## Tools & Technologies
- Postman
- REST API
- JSON
- HTTP Methods: GET, POST, PUT, PATCH, DELETE
- DummyJSON API
- Reqres API

## API Details
**Primary API:** DummyJSON  
**Base URL:** https://dummyjson.com

**Additional API:** Reqres  
**Base URL:** https://reqres.in

## Testing Phases

### Phase 1 – Postman Setup
- Created Postman Collection and Environment.
- Configured environment variables and base URLs.

### Phase 2 – Reqres Chained API Testing
- Login API
- Create User API
- Fetch User API
- Update User API
- Delete User API
- Request chaining and response validation.

### Phase 3 – DummyJSON Functional Testing
- Positive Functional Testing
- Negative Functional Testing
- Request and response validation
- Status code and input validation

### Phase 4 – DummyJSON Security Testing
- Authentication Testing
- Authorization Testing
- Input Security Testing
- Sensitive Data Exposure Checks
- HTTP Header Validation
- Unauthorized Access Checks

## Test Execution Summary

| Metric | Result |
|---|---:|
| Total Test Cases | 60 |
| Passed | 47 |
| Failed | 13 |
| Pass Percentage | 78.33% |
| Fail Percentage | 21.67% |
| Unique Defect Findings | 12 |

## Defect Reporting
A total of 12 unique defect findings were documented across functional and security testing scenarios.

## Project Documentation
- Positive Test Cases
- Negative Test Cases
- Security Test Cases
- Test Execution Summary
- Failed Test Cases
- Final Execution Report
- Defect Report
- Test Completion Report
- API Test Coverage
- Final Project Summary

## Key Skills Demonstrated
- Manual API Testing
- Postman
- REST API Testing
- HTTP Methods and Status Codes
- Request and Response Validation
- JSON
- Positive and Negative Testing
- Authentication and Authorization Testing
- Security Testing
- Test Case Design and Execution
- Defect Reporting

## Project Limitations
DummyJSON and Reqres are demo APIs. Certain create, update, and delete operations may be simulated and do not represent persistent production data changes. Security observations are limited to the behavior of these demo APIs and are not confirmed vulnerabilities in a production system.

## Conclusion
This project provided practical experience in designing and executing manual API test cases, validating API responses, identifying unexpected behavior, and documenting testing results and defects using Postman.
