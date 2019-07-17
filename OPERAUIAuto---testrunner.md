D:\qaautomation\ui\auto\OPERAUIAuto\src\main\java\com\oracle\hgbu\opera\qaauto\ui\autosuite
**TestRunner.java**

public class TestRunner {

	public static void main(String  testng[]) {

		//new TestRunner().runSuite(testng[0]);

		try {
			Utils.emailtrigger();
		} catch (Exception e) {			
			e.printStackTrace();
		}

	}

	public void runSuite(String suite)
	{
		// Create object of TestNG Class
		TestNG runner = new TestNG();
		runner.addListener(new CustomReport());
		// Create a list of String
		List<String> suitefiles = new ArrayList<String>();

		// Add xml file which you have to execute

		suitefiles.add(suite+".xml");

		// now set xml file for execution
		runner.setTestSuites(suitefiles);

		// finally execute the runner using run method
		runner.run();
	}

	public void runSuite()
	{
		// Create object of TestNG Class
		TestNG runner = new TestNG();
		runner.addListener(new CustomReport());
		// Create a list of String
		List<String> suitefiles = new ArrayList<String>();

		// Add xml file which you have to execute
		suitefiles.add("config.xml");

		// now set xml file for execution
		runner.setTestSuites(suitefiles);

		// finally execute the runner using run method
		runner.run();
	}

}

*************************************************************************************************************************
D:\qaautomation\ui\auto\OPERAUIAuto\src\main\java\com\oracle\hgbu\opera\qaauto\ui\crm
**CRMTestRunner.java**

public class CRMTestRunner {

	public static void main(String  testng[]) {
		
		//CRMProfileTestRunner crm =new CRMProfileTestRunner();
		//crm.runProfile();
		//crm.runProfileSuite("profile");
		
		new CRMTestRunner().runSuite(testng[0]);
	
		try {
			//Utils.emailtrigger();
		} catch (Exception e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}
		
	}
	
	public void runSuite(String suite)
	{
		// Create object of TestNG Class
		TestNG runner = new TestNG();
		runner.addListener(new CustomReport());
		// Create a list of String
		List<String> suitefiles = new ArrayList<String>();

		// Add xml file which you have to execute
		
		suitefiles.add(suite+".xml");

		// now set xml file for execution
		runner.setTestSuites(suitefiles);

		// finally execute the runner using run method
		runner.run();
	}

}

*************************************************************************************************************************
D:\qaautomation\ui\auto\OPERAUIAuto\src\main\java\com\oracle\hgbu\opera\qaauto\ui\rsv
**RSVTestRunner.java**

public class RSVTestRunner {

	public static void main(String  testng[]) {
		
		new RSVTestRunner().runSuite(testng[0]);
	
		
		//RSVTestRunner rsv =new RSVTestRunner();
		//rsv.runReservation();
		//rsv.runReservationSuite(testng[0]);
					
		try {
			//Utils.emailtrigger();
		} catch (Exception e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}
		
	}
	
	public void runSuite(String suite)
	{
		// Create object of TestNG Class
		TestNG runner = new TestNG();
		runner.addListener(new CustomReport());
		// Create a list of String
		List<String> suitefiles = new ArrayList<String>();

		// Add xml file which you have to execute
		
		suitefiles.add(suite+".xml");

		// now set xml file for execution
		runner.setTestSuites(suitefiles);

		// finally execute the runner using run method
		runner.run();
	}

}