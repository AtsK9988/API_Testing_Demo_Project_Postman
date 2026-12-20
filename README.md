\# Restful-Booker API Testing (Postman)



Manual API testing project using Postman on the Restful-Booker demo API. It covers positive, negative and boundary test cases for authentication and booking CRUD operations.



\*\*API under test:\*\* https://restful-booker.herokuapp.com

\*\*API documentation:\*\* https://restful-booker.herokuapp.com/apidoc/index.html



\## Tools Used

\- Postman (desktop app)

\- Restful-Booker demo API

\- JavaScript (Postman test scripts)

\- GitHub



\## Project Structure

```

API\_Testing\_Demo\_Project\_Postman/

├── postman/        Collection and environment JSON files

├── screenshots/    Request, response and test run evidence

├── reports/        Test case sheet and bug report

└── README.md

```



\## Endpoints Covered

| Method | Endpoint | Purpose |

|---|---|---|

| GET | /ping | Health check |

| POST | /auth | Generate token |

| GET | /booking | Get all booking IDs (with filters) |

| GET | /booking/{id} | Get one booking |

| POST | /booking | Create booking |

| PUT | /booking/{id} | Full update |

| PATCH | /booking/{id} | Partial update |

| DELETE | /booking/{id} | Delete booking |



\## Test Coverage

| Module | Test Cases | Status |

|---|---|---|

| Auth | TC01 to TC05 | Done |

| Create Booking | TC06 to TC18 | Done |

| Read Booking | TC19 to TC26 | In progress |

| Update \& Delete | TC27 to TC39 | Pending |

| General | TC40 to TC42 | Pending |



Total: \[42] test cases (\[number] positive, \[number] negative)



\## What Each Request Validates

\- Status code

\- Response time under 2000 ms

\- Response body fields and data types

\- Token and booking ID passed between requests using environment variables



\## How to Run

1\. Install Postman.

2\. Import `postman/Restful-Booker.postman\_collection.json`.

3\. Import `postman/Restful-Booker-QA.postman\_environment.json`.

4\. Select the \*\*Restful-Booker QA\*\* environment (top right).

5\. Run the folders in order: 01 Auth, 02 Create Booking, 03 Read Booking, 04 Update \& Delete.



\*\*Note:\*\* the demo server resets its data every few minutes. Run \*\*TC01\*\* (auth) and \*\*TC06\*\* (create booking) right before the update and delete tests so the token and booking ID are fresh.



\## Bugs Found

| Bug ID | Endpoint | Summary | Severity |

|---|---|---|---|

| BUG-001 | POST /auth | Wrong credentials return 200 OK with "Bad credentials" instead of 401 | Medium |

| BUG-002 | POST /booking | Missing required fields return 500 instead of 400 | Medium |

| BUG-003 | POST /booking | Checkout date before check-in date is accepted | Medium |

| BUG-004 | POST /booking | Negative total price is accepted | Medium |

| \[add more] | | | |



Only list a bug after you have confirmed the real response in Postman.



\## Screenshots

See the `screenshots/` folder:

\- `01\_Auth\_Run\_Results.png`

\- `02\_Create\_Booking\_Run\_Results.png`

\- \[add more as you go]



\## Learnings

\- Writing Postman test scripts with `pm.test` and `pm.expect`

\- Using environment variables to chain requests

\- Testing positive, negative and boundary scenarios

\- Documenting and reporting API bugs



\## Author

\[Your name]

\[Your LinkedIn or email]

