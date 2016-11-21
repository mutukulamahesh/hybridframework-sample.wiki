<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE suite SYSTEM "http://testng.org/testng-1.0.dtd">
<suite name="CARM_Test_Suite" parallel="none">
<listeners>
      <listener class-name="utility.CustomReport"/>
      <listener class-name="org.uncommons.reportng.HTMLReporter"/>
      <listener class-name="org.uncommons.reportng.JUnitXMLReporter"/>
      <!--<listener class-name="utility.HTMLReporter"/> -->
      
  </listeners>
  <test name="CARM_TestEnv">
    <classes>
       <class name="testCases.NewTest"/>
      </classes>
  </test> <!-- Test -->
  <!--<test name="CARM_Sanity">
    <classes>
       <class name="testCases.TC_Sanity"/>
      </classes>
  </test> --> <!-- Test -->
  <!-- 
  <test name="CARM_Customer_Create">
    <classes>
            <class name="testCases.TC_Customer"/>
    </classes>
  </test> -->  <!-- Test --> 
</suite> <!-- Suite -->	
