addition and deletion of functions makes the framework flexible 
enough to use it for any other application. 
3.1.3. Selenium.rb 
The Selenium.rb holds all the built-in functions of Selenium tool. 
This Ruby file is a part of the Selenium Open Source Test Automation 
Framework and performs those actions of application under test. 
3.1.4. Object Repository 
Selenium learns the interface of an application by learning the 
application’s objects and their corresponding property values and 
objects descriptions. The object repository is the place where 
Selenium recognizes and stores information such as properties, 
values, etc. 
With this object repository, the tool identifies the application and 
executes the business flows as per the functions in the Test script. 
If any one or more of the object’s property values in the application 
differs from the property values stored in the object repository, the 
tool will not identify the object and the script will fail. 
Therefore, it is necessary to change the property value in the object 
repository if it differs from the property value in the application. 
Test objects can be stored in two types of object repositories: 
• Shared object repository – objects stored in a file that can be 
shared and accessed by multiple tests. 
• Local object repository – objects stored in a file that is related 
with one specific action, so that only that action can access the 
stored objects 
A combination of both local and shared object repositories can also 
be used. The best practice here is to keep a shared repository that 
can be used across all test cases.
3.1.5. Keywords 
Keywords trigger specific functions in the framework to perform a 
specific operation on the desired object in the application. These 
keywords are fed as an input Excel sheet, which will be fed in by the 
importdata.rb. The Excel sheet contains the keywords that describe 
the desired actions. This also provides additional data needed as 
input to the application, the benchmark information to verify the 
state of components, and the application in general. 
Ideally, the keyword (vocabulary) should be written in such a way 
that the keywords are recognizable and suitable for manual testing.
Achieving this crossover capability allows us to create one test case 
for both automated and manual test cases. It is this feature that 
makes the keyword-driven framework powerful. 
3.1.6. External Test Data 
External test data is given as inputs to the test scripts to perform 
the same operations on the application using different set of data. 
This spreadsheet holds multiple combinations of inputs to be fed to 
test the application. The best practice here is to keep the data 
sheet in a common place, preferably in the test management tool.