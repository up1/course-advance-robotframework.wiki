# Working with Data Driver library

## Step 1 :: Install [Data Driver Library](https://pypi.org/project/robotframework-datadriver/)
```
$pip install robotframework-datadriver
```

## Step 2 :: Working with Data Driver Library with robot script

```
*** Settings ***
Documentation   Test the employee Python script, data driven approach
Library    OperatingSystem
Library    DataDriver    file=data_driver.csv    dialect=unix
Test Setup    Clear Employees List
Test Teardown    Clear Employees List
Test Template    Add Employee Template

*** Variables ***
${APPLICATION}    employee.py

*** Test Cases ***
Add Employee    ${first_name}    ${last_name}

*** Keywords ***
Add Employee Template
    [Documentation]  Add an employee template
    [Arguments]  ${first_name}  ${last_name}
    Add Employee    first_name=${first_name}    last_name=${last_name}
    ${output}=    Retrieve Employees List
    Should Be Equal    ${output}    ['${first_name} ${last_name}']

Add Employee
    [Documentation]  Add an employee to the list of employees
    [Arguments]  ${first_name}  ${last_name}
    ${rc}  ${output}=  Run and Return RC and Output    ${APPLICATION} add_employee ${first_name} ${last_name}
    Should Be Equal As Integers    ${rc}    0

Clear Employees List       
    [Documentation]  Clears the list of employees
    ${rc}  ${output}=  Run and Return RC and Output  ${APPLICATION} remove_all_employees
    Should Be Equal As Integers  ${rc}   0

Retrieve Employees List
    [Documentation]  Return the list of employees
    ${rc}  ${output}=  Run and Return RC and Output  ${APPLICATION} list_employees
    Should Be Equal As Integers  ${rc}  0
    [Return]  ${output}
```

## Step 3 :: Create csv file = data_driver.csv
```
${first_name},${last_name}
FNAME1,LNAME1
FNAME2,LNAME2
FNAME3,LNAME3
```