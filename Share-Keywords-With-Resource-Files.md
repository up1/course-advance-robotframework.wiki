# Share Keywords With Resource Files

## Step 1 :: Create file employee.py
```
import csv
import os
import sys

EMPLOYEE_FILE = 'employees.csv'


def add_employee(first_name, last_name):
    """
    Adds an employee to the list of employees
    :param first_name: The first name of the employee
    :param last_name: The last name of the employee
    :return: None
    """
    with open(EMPLOYEE_FILE, 'a', newline='') as csv_file:
        writer = csv.writer(csv_file, delimiter=',', quotechar='"', quoting=csv.QUOTE_ALL)
        writer.writerow([first_name, last_name])


def list_employees():
    """
    Print the list of stored employees
    :return: None
    """
    employees_list = []
    if os.path.exists(EMPLOYEE_FILE):
        with open(EMPLOYEE_FILE, newline='') as csv_file:
            reader = csv.reader(csv_file, delimiter=',', quotechar='"')

            for row in reader:
                employees_list.append(' '.join(row))

    print(employees_list)


def remove_all_employees():
    """
    Remove all employees, the file is removed
    :return: None
    """
    if os.path.exists(EMPLOYEE_FILE):
        os.remove(EMPLOYEE_FILE)
    else:
        print("The file does not exist")


if __name__ == '__main__':
    actions = {'add_employee': add_employee,
               'list_employees': list_employees,
               'remove_all_employees': remove_all_employees}

    action = sys.argv[1]
    args = sys.argv[2:]
    actions[action](*args)
```

## Step 2 :: Run with Python 3
List all employees
```
$python employee.py list_employees
```

Add employee
```
$python employee.py add_employee first_name last_name
```

Remove all employees
```
$python employee.py remove_all_employees
```

## Step 3 :: Create resource file to use employee.py

employee.resource
```
*** Settings ***
Documentation  Resource for Employee interactions
Library   OperatingSystem

*** Variables ***
${APPLICATION}     python3  employee.py

*** Keywords ***
Clear Employees List       
    [Documentation]  Clears the list of employees
    ${rc}  ${output}=  Run and Return RC and Output  ${APPLICATION} remove_all_employees
    Should Be Equal As Integers  ${rc}   0

Retrieve Employees List
    [Documentation]  Return the list of employees
    ${rc}  ${output}=  Run and Return RC and Output  ${APPLICATION} list_employees
    Should Be Equal As Integers  ${rc}  0
    [Return]  ${output}

Add Employee
    [Documentation]  Add an employee to the list of employees
    [Arguments]  ${first_name}  ${last_name}
    ${rc}  ${output}=  Run and Return RC and Output    ${APPLICATION} add_employee ${first_name} ${last_name}
    Should Be Equal As Integers    ${rc}    0
```

## Step 4 :: Create robot script to use resource file
```
*** Settings ***
Documentation    Test the employee Python script
Library    OperatingSystem
Resource    employee.resource

*** Test Cases ***
Empty Employees List
    [Documentation]    Verify the output of an empty employees list
    [Setup]    Clear Employees List
    ${output}=    Retrieve Employees List
    Should Be Equal    ${output}    []

Add Employee
    [Documentation]    Verify adding an employee
    [Setup]    Clear Employees List
    Add Employee    first_name=FNAME  last_name=LNAME
    ${output}=    Retrieve Employees List
    Should Be Equal    ${output}    ['FNAME LNAME']
    [Teardown]    Clear Employees List
```

## Step 5 :: Generate library document with libdoc
```
$python3 -m robot.libdoc -f html employee.resource employee.html
```
