3.1.7. Global Variables 
Global variables to be used across all the test cases should be 
defined and kept in a common place and should be provided as an input 
to the framework. After defining a variable to refer to a test 
object, you can use the variable instead of the entire object 
hierarchy in other statements. Using variables in this way makes the 
script easier to read and maintain. These global variables can also 
be used to store runtime values and used again in another script. 
3.1.8. Reporting 
After execution of the test script, it is necessary to get the 
results of the execution. The reports are customized in the framework 
such that the summary report and the detailed report are stored in 
html format. This provides report details for which test scripts have 
failed or passed while running a test suite. The summary report 
provides details of execution, duration, test start time and end 
time. The detailed reports describe exceptional cases handled, steps 
passed, and steps failed. These functions are customized in the 
importdata.rb. This helps in performing effective analysis on the 
execution report.