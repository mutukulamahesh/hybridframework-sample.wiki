Setup Java Home and PATH Variables

To start using Java, we need to configure Windows environment variables. The JAVA_HOME variable needs to be set and the PATH variable needs to be modified to include the Java binaries folder.
1.On Windows Start Menu, type "env", it will perform a search for you.
2.From the search results list, select "Edit environement variables for your account".
3.On Environment Variables screen, click on New button to create environment variable.
4.Now, enter JAVA_HOME as the variable name, and your JDK installation base directory as the value, for example: C:\SWDTOOLS\jdk1.7.0_55-x64
5.Click OK to add the variable.
6.The PATH environment variable already exists. Select it and click Edit to modify. It must be modified by adding the following text at the end:
;%JAVA_HOME%\bin 
7.Java is now ready and available for use in the command line.


Verify the Java Installation
•Before you start using it, the setup and availability of Java needs to be verified. This can be done by executing the following command line:


java -version
•If Java has been correctly installed and setup, you will see something resembling the following output:


java version "1.7.0_55"
Java(TM) SE Runtime Environment (build 1.7.0_55-b13)
Java HotSpot(TM) 64-Bit Server VM (build 24.55-b03, mixed mode)
•If your operating system cannot find the java command, make sure that your PATH environment variable and JAVA_HOME environment variable have been properly set.