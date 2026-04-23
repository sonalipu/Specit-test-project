 # Feature Name
 Employee attendance application


## Business Goal
The application should track the employee daily attendance with leaves and holidays to calculte the salary.

## User Stories
 
As an HR manager, I want the application to track employee daily attendance, including leaves and holidays, so that salary can be calculated accurately.
## Acceptance Criteria
Attendance is recorded daily for each employee
Approved leaves are considered in attendance
Company holidays are automatically included
Salary calculation reflects attendance, leaves, and holidays correctly.

## Edge Cases
Test Case ID: TC_Login_01
Title: Verify successful login

Precondition: User is registered
Steps:
Open login page
Enter valid username
Enter valid password
Click login
Expected Result: User is redirected to dashboard

Test Case ID: TC_Login_02
Title: Verify error on invalid password

Precondition: User is registered
Steps:
Open login page
Enter valid username
Enter wrong password
Click login
Expected Result: Error message is displayed

✅ Test Case 1: Record Daily Attendance
Test Case ID: TC_01
Description: Verify employee attendance is recorded correctly
Precondition: Employee exists in system
Steps:
Mark employee as “Present” for the day
Expected Result: Attendance is saved as “Present” for that date
✅ Test Case 2: Mark Employee Absent
Test Case ID: TC_02
Steps:
Do not mark attendance for the day / mark as absent
Expected Result: System records employee as “Absent”
✅ Test Case 3: Apply Leave
Test Case ID: TC_03
Steps:
Apply leave for specific dates
Get approval
Expected Result: Days are marked as “Leave” instead of absent
✅ Test Case 4: Holiday Handling
Test Case ID: TC_04
Steps:
Add a company holiday
Expected Result:
All employees marked as “Holiday”
No deduction in salary
✅ Test Case 5: Salary Calculation – Full Attendance
Test Case ID: TC_05
Steps:
Employee is present all working days
Expected Result: Full salary is calculated
✅ Test Case 6: Salary Deduction for Absence
Test Case ID: TC_06
Steps:
Mark employee absent for few days
Expected Result: Salary is reduced based on absent days
✅ Test Case 7: Salary Calculation with Leaves
Test Case ID: TC_07
Steps:
Apply approved leaves
Expected Result:
Paid leaves → no deduction
Unpaid leaves → salary deduction
✅ Test Case 8: Combination Scenario
Test Case ID: TC_08
Steps:
Mix of Present, Leave, Holiday, Absent
Expected Result: Salary calculated correctly considering all factors
✅ Test Case 9: Edge Case – No Attendance Data
Test Case ID: TC_09
Steps:
No attendance recorded for employee
Expected Result: System treats days as absent or per business rule
✅ Test Case 10: Multiple Employees Calculation
Test Case ID: TC_10
Steps:
Run salary calculation for multiple employees
Expected Result: Each employee salary calculated independently and correctly
## Dependencies
Other systems or teams

## Notes
Additional info