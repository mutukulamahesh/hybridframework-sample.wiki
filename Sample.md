3.1.1. Main.rb 
The Main.rb acts as a driver script and drives the script execution. 
It is the few lines of Ruby program that will invoke the process of 
reading the test scripts in the form of excel sheets. The Main.rb 
interacts with the Selenium server to launch the browser. 
This forms the backbone of the Automation Framework. All the coding 
logic is in the form of a user-defined Ruby scripting. It involves 
importing the test suite, test script, and object repository located 
in the form of Excel sheets. It holds the function for customizing 
the reports. 
3.1.2. Functionlibrary.rb 
The functionlibrary.rb synchronizes the keywords with the framework 
and the object repository. This script calls the functions from the 
function library, which reads the keywords, objects, and parameters 
and performs appropriate actions as per the functions in the function 
library. All these functions are stored in the FL. It is the place 
where most of the scripts reside and the place where customization 
can be done in the script for the project. The FL is the only 
component in the framework that has to be changed in case the 
application is migrating from one platform to the other. This