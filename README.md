# ShopSure-Manual-Testing

## Author
- **Name:** Binisha Guragain
- **Internship Specialization:** Quality Assurance

## Test Area Covered
- **Registration**
- **Login**
- **Product Listing**
- **Product details**
- **Product search**
- **Product category or filter**
- **Add to Cart**
- **Remove from Cart**
- **Quantity Changes**
- **Checkout form and input validation**
- **Basic responsiveness, usability and interface consistency**

## Tools Used
Google Chrome, Microsoft Excel, Github

## File Structure 
```
├──README.md
├──BugReport_AutomationExercise.xlsx
├── Test_Scenario_Automationexercise.xlsx
├── TestCase - AutomationExercise.xlsx
├── BugReport_AutomationExercise.xlsx
├──Bug_Images
└── ExecutionSummary.md
```
## Test Environment
- **Website:** https://automationexercise.com/
- **Browser:** Chrome 159.0.8154.113
- **Device:** Windows laptop
- **Test Data:** Fake Data

## How to Read and Reproduce
1. Read test_plan.md for the testing approach.
2. Open the test scenarios file to see what was tested.
3. Open the test cases file and follow the preconditions, steps and test data.
4. Compare your result with the expected result.
5. Check the bug report for failed cases and ExecutionSummary.md for overall results.

To reproduce, create a new account with fake details. 
For mobile testing, press F12, then Ctrl+Shift+M, and set the size to 360 × 800.

## Bugs
| ID | Bug | Severity |
|---|---|---|
| Bug_01 | Very short password is accepted | Medium |
| Bug_02 | Account is created with letters in a mobile number | Medium |
| Bug_03 | No message was shown when product search had no result | Low | 
| Bug_04 | Product can be added to cart with zero quantity | High |
| Bug_05 | Order is confirm with letters as card number | Critical | 
| Bug_06 | Order is confirmed with an invalid card expiry date | Critical | 




