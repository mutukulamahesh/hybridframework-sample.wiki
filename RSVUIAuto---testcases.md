D:\qaautomation\ui\auto\RSVUIAuto\src\main\java\com\oracle\hgbu\opera\qaauto\ui\rsv\testcases\reservation

**Reservation.java**

public class Reservation extends Utils {
	
	/*******************************************************************
	- Description: Creates a Reservation from LTB Screen
	- Input: Profile, Source, Market Codes and Reservation Type, Payment Method
	- Output: Confirmation Num
	- Author: mahesh
	- Date: 6/12/2018
	- Revision History:
	                - Change Date
	                - Change Reason
	                - Changed Behavior
	                - Last Changed By
	********************************************************************/
	@Test(priority = 1,groups = {"BAT"},alwaysRun = true)
	public void createReservation() throws Exception {
		
		String methodName = Utils.getMethodName();
		String testName = Utils.getClassName() + "@" + Utils.getMethodName();
		 
	    System.out.println("methodName: "+methodName);
		try {
			Utils.takeScreenshot(driver, methodName);
			logger.log(LogStatus.INFO, "<b> Verify able to Create a new Reservation </b>");
			
			HashMap<String, String> resvMap = ExcelUtils.getDataByRow(OR.getConfig("Path_ReservationData"), "Reservation", "createReservation");
			String ConfirmationNum = ReservationPage.createReservationFromLTB(resvMap);
			System.out.println("ConfirmationNum: "+ConfirmationNum);
			ExcelUtils.setDataByRow(OR.getConfig("Path_ReservationData"), "Reservation", "createReservation","ConfirmationNum", ConfirmationNum);
			Thread.sleep(3000);
			Utils.tearDown();

		} catch (Exception e) {
			Utils.takeScreenshot(driver, methodName);
			logger.log(LogStatus.FAIL, "Reservation not created :: Failed");
			logger.log(LogStatus.FAIL, "Exception occured in test due to:" + e);
			logger.log(LogStatus.FAIL, extentLogger.addScreenCapture(ReportsClass.getScreenshot(driver, testName)));
			throw (e);
		}
	}
	
	
	/*******************************************************************
    -  Description: Search for a Reservation Using Advance Search
    - Input: Confirmation Num
    - Output: Confirmation Num
    - Author: mahesh
    - Date: 6/12/2018
    - Revision History:
                    - Change Date
                    - Change Reason
                    - Changed Behavior
                    - Last Changed By
//    ********************************************************************/
    @Test(priority = 2,groups = {"BAT"},alwaysRun = true) // , enabled=false , groups = { "bat" }
    public void reservationAdvanceSearch() throws Exception {

        String methodName = Utils.getMethodName();
        String testName = Utils.getClassName() + "@" + Utils.getMethodName();
        
        System.out.println("methodName: "+methodName);
        try {

            Utils.takeScreenshot(driver, methodName);
            logger.log(LogStatus.INFO, "<b> Verify able Search a reservation using advance search </b>");

            String ConfNum = ExcelUtils.getCellData(OR.getConfig("Path_ReservationData"), "Reservation", "createReservation", "ConfirmationNum");
            System.out.println("ConfNum: "+ConfNum);
            ReservationPage.reservationAdvanceSearch(ConfNum);
            Thread.sleep(3000);
            
            Utils.tearDown();

        } catch (Exception e) {
            Utils.takeScreenshot(driver, methodName);
            logger.log(LogStatus.FAIL, "Reservation Search not done :: Failed");
            logger.log(LogStatus.FAIL, "Exception occured in test due to:" + e);
            logger.log(LogStatus.FAIL, extentLogger.addScreenCapture(ReportsClass.getScreenshot(driver, testName)));
            throw (e);
        }

    }

}

**************************************************************************************************************************

**RSVTestRunner.java**


public class RSVTestRunner {

	public static void main(String  testng[]) {
		
		//new RSVTestRunner().runReservationSuite(testng[0]);
		new RSVTestRunner().runReservation();
		
		try {
			Utils.emailtrigger();
		} catch (Exception e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}
		
	}
	
	public void runReservation()
	{
		// Create object of TestNG Class
		TestNG runner = new TestNG();
		runner.addListener(new CustomReport());
		// Create a list of String
		List<String> suitefiles = new ArrayList<String>();

		// Add xml file which you have to execute
		suitefiles.add("BAT_RSV.xml");

		// now set xml file for execution
		runner.setTestSuites(suitefiles);

		// finally execute the runner using run method
		runner.run();
	}
	
	public void runReservationSuite(String suite)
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