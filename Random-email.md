# Random email

## Step 1 :: Create python file

MyRandomLib.py
```
import random
import string

class MyRandomLib:

    ROBOT_LIBRARY_SCOPE = 'GLOBAL' #TEST CASE | TEST SUITE

    def random_mobile_number(self):
        part_1 = "".join(random.choice("89"))
        part_2 = "".join(random.sample(string.digits, 9))
        return "0" + part_1 + part_2
```

## Step 2 :: Create robot script
```
*** Settings ***
Library   ./MyRandomLib.py 

*** Test Cases ***
Try random mobile number
    ${result}=    Random Mobile Number
    Log To Console    ${result}

Try more
    FOR    ${index}    IN RANGE    10
        ${result}=    Random Mobile Number
        Log To Console    ${result}
    END
```

Step 3 :: Generate library document with libdoc
```
$python3 -m robot.libdoc -f html MyRandomLib report.html
```