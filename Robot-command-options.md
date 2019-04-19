```
# Add timestamp to output/log/report files
$robot -T try_to_fail.robot

#Custom output directory
$robot -d temp01 try_to_fail.robot

# Custom output file
$robot -o myoutput.xml  try_to_fail.robot

# Random all files and test cases
$robot --randomize all *.robot

# Stop running test on failure test case
$robot --exitonfailure try_to_fail.robot

# Combine
$robot --randomize all --exitonfailure *.robot

```