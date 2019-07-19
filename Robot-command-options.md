## Robot command
```
# Send data from command line
$robot -v key1:value1 -v key2:value2 file.robot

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

## Pabot command
```
$robot flow_dress_sorting.robot
$pabot --testlevelsplit flow_dress_sorting.robot
```