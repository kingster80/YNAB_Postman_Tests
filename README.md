# YNAB API Postman Tests

A collection of API tests for the YNAB (You Need A Budget) API built using Postman.

## Overview
This collection was built to demonstrate API testing skills using a real world financial 
application. It covers authorization validation, data retrieval, and response structure 
verification using Postman's built-in test scripting.

## Tools Used
- Postman
- YNAB API (https://api.ynab.com/v1)
- JavaScript (Postman test scripts)

## Environment Variables
| Variable | Description |
|----------|-------------|
| `base_url` | https://api.ynab.com/v1 |
| `auth_token` | YNAB personal access token |
| `budget_id` | ID of the budget being tested |
| `user_id` | Automatically set after Authorization request runs |

## Test Collection

### 1. Authorization
**GET** `{{base_url}}/user`

Validates that the API token is valid and the user endpoint returns expected data.

**Tests:**
- Status code is 200
- Response contains user data
- User has an ID
- User ID saved to environment variable

---

### 2. Budget ID
**GET** `{{base_url}}/budgets`

Retrieves all budgets and automatically saves the budget ID to the environment variable 
for use in subsequent requests.

**Tests:**
- Status code is 200
- Response contains budget data
- Budgets is an array
- Budget ID saved to environment variable

---

### 3. Categories
**GET** `{{base_url}}/budgets/{{budget_id}}/categories`

Retrieves all budget categories and validates the response structure.

**Tests:**
- Status code is 200
- Response contains category groups
- Bills category group exists

## Test Results
All 10 tests passing across 3 requests.

## Key Testing Concepts Demonstrated
- Bearer token authentication
- Environment variables for dynamic and reusable requests
- Response body validation
- Data type validation
- Automatic environment variable population from response data
- Status code validation
- Negative and edge case awareness

## Setup Instructions
1. Download and install Postman
2. Create a free account at https://app.ynab.com
3. Generate a personal access token at https://app.ynab.com/settings/developer
4. Create a new environment in Postman with the following variables:
   - `base_url` = `https://api.ynab.com/v1`
   - `auth_token` = your personal access token
5. Run the requests in order:
   - Authorization first (sets user_id)
   - Budget ID second (sets budget_id)
   - Categories third (uses budget_id)

## Related Projects
- [Playwright TypeScript SauceDemo Project](https://github.com/kingster80/Playwright_Typescript_SauceDemo_Project) 
— End to end browser automation using Playwright, TypeScript, and BDD with Cucumber