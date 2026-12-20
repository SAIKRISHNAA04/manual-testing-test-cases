# Manual Testing Test Cases

Manual testing practice repository by Varikuppala Sai Krishna, Fresher QA Engineer based in Hyderabad, India.

## Skills covered
- Test case design, functional testing and regression testing
- Positive, negative, boundary value and equivalence partitioning scenarios
- Defect reporting with clear steps, expected vs actual results

## Sample test case table

| ID | Scenario | Steps | Expected Result | Priority |
| --- | --- | --- | --- | --- |
| TC_LOGIN_01 | Valid login | 1. Open login page 2. Enter valid email and password 3. Click Login | User is redirected to dashboard | High |
| TC_LOGIN_02 | Invalid password | 1. Open login page 2. Enter valid email and wrong password 3. Click Login | Error message is shown and user stays on login page | High |
| TC_LOGIN_03 | Empty fields | 1. Open login page 2. Leave fields blank 3. Click Login | Required-field validation messages are shown | Medium |
| TC_SEARCH_01 | Search with keyword | 1. Enter a valid keyword 2. Click Search | Matching results are displayed | High |
| TC_SEARCH_02 | Search with no results | 1. Enter a keyword with no matches 2. Click Search | "No results found" message is displayed | Medium |
| TC_PAY_01 | Successful payment | 1. Add item to cart 2. Go to checkout 3. Enter valid payment details 4. Pay | Payment succeeds and order confirmation is shown | High |
| TC_PAY_02 | Failed payment | 1. Go to checkout 2. Enter invalid card details 3. Pay | Payment is declined with a clear error message | High |

## Example test scenarios
### Login
- Valid credentials, invalid password, unregistered email, empty fields, password masking, forgot-password link

### Search
- Exact keyword, partial keyword, special characters, empty search, filters and sorting

### Payment
- Valid card, expired card, insufficient funds, cancelled payment, duplicate submit, order confirmation email

## Bug report format

```text
Bug ID: BUG_001
Title: Login button does not respond with valid credentials
Module: Login
Environment: Chrome, Windows, build/version
Severity: Major
Priority: High
Steps to reproduce:
1. Open the login page
2. Enter valid email and password
3. Click Login
Expected result: User is redirected to the dashboard
Actual result: Nothing happens; user stays on the login page
Attachments: Screenshot/video
Status: New
```

## Learning goals
- Write clear, reusable test cases from requirements
- Improve defect reporting and regression test selection
