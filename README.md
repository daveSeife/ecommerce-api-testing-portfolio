# E-commerce API Testing Portfolio

## Project Overview

This project contains API tests created using Postman against the [DummyJSON API](https://dummyjson.com/).

The purpose of the project is to demonstrate API testing skills, including validating responses, testing authentication, checking error scenarios, and running automated test collections.

## Tools Used

- Postman
- JavaScript (Postman test scripts)
- Git and GitHub
- DummyJSON REST API

## API Test Coverage

### Products
- Retrieve a product
- Retrieve a product that does not exist
- Create a product
- Replace a product using PUT
- Partially update a product using PATCH
- Delete a product
- Test pagination
- Search products

### Authentication
- Successful login
- Invalid login credentials
- Retrieve the authenticated user's profile
- Bearer token authentication

## Automation

The Postman collection includes:

- Automated status code assertions
- JSON response validation
- Field and data type validation
- Environment and collection variables
- Dynamic test data
- Request chaining
- Before-request scripts
- After-response scripts
- Collection-level scripts
- Collection Runner execution

## Test Execution Results

The latest full collection run reported:

| Metric | Result |
|---|---:|
| Total tests | 50 |
| Passed | 50 |
| Failed | 0 |
| Pass rate | 100% |

See [API Test Execution Report](test-results/API-Test-Execution-Report.md) for details.

## Project Structure

```text
ecommerce-api-testing-portfolio/
├── postman/
│   └── QA-Engineer-API-Testing-Portfolio.json
├── test-results/
│   └── API-Test-Execution-Report.md
├── bug-reports/
├── test-plan/
├── .gitignore
└── README.md
```

## Limitations

DummyJSON is a demonstration API. Some write operations return successful responses without permanently persisting changes.

The collection accounts for this behavior in its assertions and test scenarios.

## Author

QA Engineer | Manual Testing | API Testing | Postman

This repository is part of my QA engineering portfolio.
