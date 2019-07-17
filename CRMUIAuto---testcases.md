D:\qaautomation\ui\auto\CRMUIAuto\src\main\java\com\oracle\hgbu\opera\qaauto\ui\crm\testcases\profile

**Profile.java**

public class Profile extends Utils {
	
	
	/*******************************************************************
    - Description: This method creates source profile
	- Input:Profile Name , communication type , communication value, address
	- Output:
	- Author:Dilip
	- Date: 1/06/2018
	- Revision History:
	                - Change Date
	                - Change Reason
	                - Changed Behavior
	                - Last Changed By
	 ********************************************************************/
	
	@Test(groups = {"SANITY"},priority = 1)
    public void createSourceProfile() throws Exception {
        String methodName = Utils.getMethodName();
         
        System.out.println("methodName: " + methodName);
        try {
            HashMap<String, String> profileMap = ExcelUtils.getDataByRow(OR.getConfig("Path_ProfileData"), "Profile",methodName);
            ProfilePage.createSourceProfile(profileMap);
          
            Utils.tearDown();
        }catch (Exception e) {
            Utils.takeScreenshot(driver, methodName);
            logger.log(LogStatus.FAIL, "Source Profile not created :: Failed");
            logger.log(LogStatus.FAIL, "Exception occured in test due to:" + e);
            logger.log(LogStatus.FAIL, extentLogger.addScreenCapture(ReportsClass.getScreenshot(driver, methodName)));
            throw (e);
        }
    }
}

**************************************************************************************************************************


**CRMProfileTestRunner.java**

public class CRMProfileTestRunner {

	public static void main(String  testng[]) {
		
//		new CRMProfileTestRunner().runProfileSuite(testng[0]);
		new CRMProfileTestRunner().runProfileSuite("BAT_Profile");
//		new CRMProfileTestRunner().runProfile();
		try {
			Utils.emailtrigger();
		} catch (Exception e) {
			e.printStackTrace();
		}
	}
	
	public void runProfile()
	{
		// Create object of TestNG Class
		TestNG runner = new TestNG();
		runner.addListener(new CustomReport());
		// Create a list of String
		List<String> suitefiles = new ArrayList<String>();

		// Add xml file which you have to execute
		suitefiles.add("BAT_Profile.xml");

		// now set xml file for execution
		runner.setTestSuites(suitefiles);

		// finally execute the runner using run method
		runner.run();
	}
	
	public void runProfileSuite(String suite)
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