# Test Summary: Restful-Booker API Testing

**Tester:** Atika Khan
**Date of testing:** 24-12-2026
**API under test:** https://restful-booker.herokuapp.com
**Tool:** Postman (desktop app)

## Scope
Authentication, create booking, read booking, update/delete booking and health check.

## Results
| Metric | Count |
|---|---|
| Total test cases | 31 |
| Passed | 20 |
| Failed (API behaves incorrectly) | 11 |
| Bugs reported | 6 |

## Results by module
| Module | Test cases |
|---|---|
| Auth | 5 |
| Create Booking | 13 |
| Read Booking | 8 |
| Update & Delete | 4 |
| General (ping) | 1 |

## Key findings
- Wrong login credentials return 200 OK instead of 401 (BUG-001).
- Missing required fields in create booking cause 500 errors instead of 400 (BUG-002).
- The API accepts invalid booking data with 200 OK: text in totalprice (BUG-003), checkout before checkin (BUG-004), wrong date format (BUG-005) and negative price (BUG-006).
- Malformed JSON is correctly rejected with 400.

## Limitations
- The demo server resets its data every few minutes, so TC01 and TC06 are run before the read, update and delete tests.
- Update & Delete is intentionally limited to 4 test cases (PUT, PATCH, PUT without token, DELETE).

## Evidence
Screenshots are in the `screenshots/` folder.
