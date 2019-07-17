D:\qaautomation\ui\auto\RSVUIAuto\src\main\java\com\oracle\hgbu\opera\qaauto\ui\rsv\component\reservation

**ReservationPage.java**

public class ReservationPage extends Utils {

public static String createReservationFromLTB(HashMap<String, String> resvMapp) throws Exception {
		String testName = Utils.getMethodName();
		System.out.println("name: " + testName);
		HashMap<String, String> resvMap = resvMapp;
		System.out.println("Map: " + resvMap);

		try {

			Utils.takeScreenshot(driver, testName);

			// Navigating to Booking menu
			Utils.WebdriverWait(100, "Reservation.booking_menu", "clickable");
			Utils.mouseHover("Reservation.booking_menu");
			Utils.click(Utils.element("Reservation.booking_menu"));
			System.out.println("clicked booking");
			logger.log(LogStatus.PASS, "Selected Bookings Menu");

			// Navigating to Reservations menu
			Utils.WebdriverWait(100, "Reservation.reservation_menu", "clickable");
			Utils.click(Utils.element("Reservation.reservation_menu"));
			System.out.println("clicked reservation");
			logger.log(LogStatus.PASS, "Selected Reservations Menu");

			// Navigating to LTB menu
			Utils.WebdriverWait(100, "Reservation.LookToBook_Menu", "clickable");
			Utils.jsClick("Reservation.LookToBook_Menu");
			System.out.println("clicked LTB");
			logger.log(LogStatus.PASS, "Selected LTB Menu");

			waitForSpinnerToDisappear(50);
			if (isExists("Reservation.New_Reservation_Button")) {
				// clicking on New Reservation Button
				WebdriverWait(100, "Reservation.New_Reservation_Button", "presence");
				mouseHover("Reservation.New_Reservation_Button");
				jsClick("Reservation.New_Reservation_Button");
				System.out.println("Look to Book Sales Screen is Displayed");
				logger.log(LogStatus.PASS, "Selected Create New reservation Button in ltb Page");
			}

			waitForPageLoad(100);
			// Validating Ltb page
			String resname = resvMap.get("ProfileName");
			WebdriverWait(100, "Reservation.ltb_valid", "presence");
			String text = Utils.getText("Reservation.ltb_valid");
			System.out.println("ltb text is " + text);
			logger.log(LogStatus.PASS, "Landed in Look To Book Page");
			// Utils.Wait(5000);
			waitForPageLoad(100);
			waitForSpinnerToDisappear(100);

			if (resvMap.get("Nights") != null) {
				Utils.textBox("Reservation.txt_ReservationEdit_Nights", resvMap.get("Nights"));
				Utils.tabKey("Reservation.txt_ReservationEdit_Nights");
				waitForSpinnerToDisappear(10);
			}

			/*
			 * // passing profile name Utils.WebdriverWait(100,
			 * "Reservation.ltb_name", "presence");
			 * Utils.textBox("Reservation.ltb_name", resname); //
			 * OR.getTestData("manage_reservation_name") System.out.println(
			 * "name entered in ltb.."); logger.log(LogStatus.PASS,
			 * "Provided Profile Name for Reservation");
			 * 
			 * if
			 * (isExists("Reservation.createReservation_frameProfileSelection"))
			 * {
			 * 
			 * driver.switchTo().frame(Utils.element(
			 * "Reservation.createReservation_frameProfileSelection")); //
			 * Thread.sleep(3000); // waitForSpinnerToDisappear(100);
			 * waitForPageLoad(100); // Select btn for profile
			 * Utils.WebdriverWait(100, "Reservation.ltb_manage_profile_select",
			 * "clickable");
			 * Utils.jsClick("Reservation.ltb_manage_profile_select");
			 * System.out.println("Selected select btn...");
			 * logger.log(LogStatus.PASS,
			 * "Selected Profile and Select btn in profile search page.."); //
			 * driver.switchTo().defaultContent(); // Thread.sleep(10000);
			 * waitForSpinnerToDisappear(100); waitForPageLoad(100); }
			 * waitForSpinnerToDisappear(100); waitForPageLoad(100); //
			 * Thread.sleep(3000); driver.switchTo().defaultContent();
			 * 
			 * // Thread.sleep(5000); waitForSpinnerToDisappear(100);
			 * waitForPageLoad(100); String titile = driver.getTitle();
			 * System.out.println("current titile :" + titile);
			 */

			// Rate and Room Options tab
			Utils.WebdriverWait(100, "Reservation.tab_RateAndRoom", "clickable");
			jsClick("Reservation.tab_RateAndRoom");
			System.out.println("selected RateAndRoom Tab in ltb..");
			logger.log(LogStatus.PASS, "Selected search btn tab_RateAndRoomin ltb page..");
			// Thread.sleep(5000);
			waitForPageLoad(100);
			// waitForSpinnerToDisappear(100);

			// passing Room Type
			Utils.WebdriverWait(100, "Reservation.txt_RoomTypes", "presence");
			System.out.println("Room_Types: " + resvMap.get("Room_Types"));
			Utils.textBox("Reservation.txt_RoomTypes", resvMap.get("Room_Types")); // OR.getTestData("manage_reservation_name")
			System.out.println("Passing Room Type..");
			logger.log(LogStatus.PASS, "Provided Room TYpe for Reservation - " + resvMap.get("Room_Types"));
			clear("Reservation.txt_RateCodes");
			waitForPageLoad(100);

			// passing Rate Codes
			Utils.WebdriverWait(100, "Reservation.txt_RateCodes", "presence");
			System.out.println("Rate_Code: " + resvMap.get("Rate_Code"));
			// clear("Reservation.txt_RateCodes");
			jsTextbox("Reservation.txt_RateCodes", resvMap.get("Rate_Code")); // OR.getTestData("manage_reservation_name")
			System.out.println("Passing Rate Code..");
			logger.log(LogStatus.PASS, "Provided Rate Code for Reservation - " + resvMap.get("Rate_Code"));
			waitForPageLoad(100);
			clear("Reservation.txt_RateCategory");
			waitForPageLoad(100);
			waitForSpinnerToDisappear(100);

			if ((isExists("Reservation.lov_RateCodeLOV"))) {
				System.out.println("Rate Code Available");
				WebdriverWait(100, "Reservation.lov_RateCodeCheckBox", "clickable");
				jsClick("Reservation.lov_RateCodeCheckBox");
				System.out.println("selected Rate Code CheckBox..");
				logger.log(LogStatus.PASS, "Selected Rate Code CheckBox..");

				WebdriverWait(100, "Reservation.btn_RateCodelovOK", "clickable");
				jsClick("Reservation.btn_RateCodelovOK");
				System.out.println("selected OK button.");
				logger.log(LogStatus.PASS, "Selected OK button.");
				waitForPageLoad(100);
			}

			waitForPageLoad(100);
			waitForSpinnerToDisappear(100);
			// profile search btn
			Utils.WebdriverWait(100, "Reservation.ltb_search_btn", "clickable");
			jsClick("Reservation.ltb_search_btn");
			System.out.println("selected search btn in ltb..");
			logger.log(LogStatus.PASS, "Selected search btn in ltb page for profile..");
			// Thread.sleep(5000);
			waitForPageLoad(100);
			waitForSpinnerToDisappear(100);

			if (!(isExists("Reservation.New_Reservation_Availability_suite"))) {
				System.out.println("No availability Available");
				logger.log(LogStatus.FAIL, "No availability Available..");
				// LoginPage.Logout();
				tearDown();
			}

			// Selecting Rate Code in Availabilty
			Utils.WebdriverWait(100, "Reservation.New_Reservation_Availability_suite", "clickable");
			scroll("down");
			mouseHover("Reservation.New_Reservation_Availability_suite");
			mouseHover("Reservation.New_Reservation_Availability_suite");
			Utils.click(Utils.element("Reservation.New_Reservation_Availability_suite"));
			// Utils.Wait(3000);
			waitForSpinnerToDisappear(100);
			waitForPageLoad(100);
			Utils.click(Utils.element("Reservation.New_Reservation_Availability_suite"));
			Utils.jsClick("Reservation.New_Reservation_Availability_suite");
			Utils.jsClick("Reservation.New_Reservation_Availability_suite");
			logger.log(LogStatus.PASS, "Selected Availability in LTB page..");

			// Selecting Select Button in Availabilty
			Utils.WebdriverWait(100, "Reservation.ltb_manage_profile_select", "clickable");
			Utils.jsClick("Reservation.ltb_manage_profile_select");
			System.out.println("Selected select btn of Availability in LTB page.....");
			logger.log(LogStatus.PASS, "Selected Select button of Availability in LTB page..");

			// Selecting Continue Booking Butoon if exists
			waitForPageLoad(100);
			// Thread.sleep(3000);
			if (isExists("Reservation.btn_ContinueBooking")) {
				Utils.WebdriverWait(100, "Reservation.btn_ContinueBooking", "clickable");
				Utils.jsClick("Reservation.btn_ContinueBooking");
				System.out.println("Selected Continue Booking btn...");
				logger.log(LogStatus.PASS, "Selected Continue Booking button of Availability in LTB page..");
			}

			// Validating Reservation Page
			waitForPageLoad(100);
			// Thread.sleep(5000);
			String te = driver.findElement(By.xpath("//div[text() = 'Stay Information']")).getText();
			System.out.println("Stay: " + te);
			logger.log(LogStatus.PASS, "Landed and validated reservation create page..");

			// passing profile name
			Utils.WebdriverWait(100, "Reservation.txt_ProfileName", "presence");
			Utils.textBox("Reservation.txt_ProfileName", resname); // OR.getTestData("manage_reservation_name")
			System.out.println("name entered in ltb..");
			logger.log(LogStatus.PASS, "Provided Profile Name for Reservation");
			waitForPageLoad(100);

			mouseHover("Reservation.New_Reservation_Reservation_Type");
			click("Reservation.New_Reservation_Reservation_Type");

			if (isExists("Reservation.createReservation_frameProfileSelection")) {

				driver.switchTo().frame(Utils.element("Reservation.createReservation_frameProfileSelection"));
				// Thread.sleep(3000);
				// waitForSpinnerToDisappear(100);
				waitForPageLoad(100);
				// Select btn for profile
				Utils.WebdriverWait(100, "Reservation.ltb_manage_profile_select", "clickable");
				Utils.jsClick("Reservation.ltb_manage_profile_select");
				System.out.println("Selected select btn...");
				logger.log(LogStatus.PASS, "Selected Profile and Select btn in profile search page.."); //
				driver.switchTo().defaultContent();
				// Thread.sleep(10000);
				waitForSpinnerToDisappear(100);
				waitForPageLoad(100);
			}
			waitForSpinnerToDisappear(100);
			waitForPageLoad(100);
			// Thread.sleep(3000);
			driver.switchTo().defaultContent();

			// Thread.sleep(5000);
			waitForSpinnerToDisappear(100);
			waitForPageLoad(100);
			String titile = driver.getTitle();
			System.out.println("current titile :" + titile);
			waitForPageLoad(100);

			// Provide Resv type
			waitForSpinnerToDisappear(100);
			waitForPageLoad(100);
			Utils.WebdriverWait(30, "Reservation.New_Reservation_Reservation_Type", "presence");
			Utils.mouseHover("Reservation.New_Reservation_Reservation_Type");
			Utils.clear("Reservation.New_Reservation_Reservation_Type");
			Utils.textBox("Reservation.New_Reservation_Reservation_Type", resvMap.get("ReservationType"));
			System.out.println("Resv Type Entered in Reservation name field");
			logger.log(LogStatus.PASS, "Provided Reservation Type " + resvMap.get("ReservationType"));

			waitForPageLoad(100);

			// Provide Resv Market code
			// Utils.Wait(3000);
			waitForSpinnerToDisappear(100);
			waitForPageLoad(100);
			// waitForPageLoad(100);
			Utils.WebdriverWait(30, "Reservation.New_Reservation_Market", "presence");
			Utils.mouseHover("Reservation.New_Reservation_Market");
			Utils.clear("Reservation.New_Reservation_Market");
			Utils.jsTextbox("Reservation.New_Reservation_Market", resvMap.get("MarketCode"));
			System.out.println("Resv Market Entered in Reservation name field");
			logger.log(LogStatus.PASS, "Provided Market Code " + resvMap.get("MarketCode"));

			//
			waitForPageLoad(100);
			// Provide Time
			Utils.WebdriverWait(30, "Reservation.New_Reservation_Arrival", "presence");
			Utils.mouseHover("Reservation.New_Reservation_Arrival");
			Utils.jsClick("Reservation.New_Reservation_Arrival");
			System.out.println("Resv time Entered in Reservation name field");

			// Provide Resv Source code
			Utils.Wait(3000);
			Utils.WebdriverWait(30, "Reservation.New_Reservation_Source", "presence");
			Utils.mouseHover("Reservation.New_Reservation_Source");
			Utils.jsTextbox("Reservation.New_Reservation_Source", resvMap.get("SourceCode"));
			// Utils.Wait(3000);
			waitForSpinnerToDisappear(100);
			waitForPageLoad(100);
			System.out.println("Resv Source Entered in Reservation name field");
			logger.log(LogStatus.PASS, "Provided Source Code " + resvMap.get("SourceCode"));

			// Provide // Time
			waitForPageLoad(100);
			Utils.WebdriverWait(30, "Reservation.New_Reservation_Arrival", "presence");
			Utils.mouseHover("Reservation.New_Reservation_Arrival");
			Utils.jsClick("Reservation.New_Reservation_Arrival");
			System.out.println("Resv time Entered in Reservation name field");

			// Provide Resv Market Code
			// Utils.Wait(3000);
			waitForSpinnerToDisappear(100);
			waitForPageLoad(100);
			// waitForPageLoad(100);
			Utils.WebdriverWait(30, "Reservation.New_Reservation_Market", "presence");
			Utils.mouseHover("Reservation.New_Reservation_Market");
			Utils.clear("Reservation.New_Reservation_Market");
			Utils.jsTextbox("Reservation.New_Reservation_Market", resvMap.get("MarketCode"));
			System.out.println("Resv Market Entered in Reservation name field");
			logger.log(LogStatus.PASS, "Provided Market Code " + resvMap.get("MarketCode"));

			// Selecting Reservation Method -CASH
			waitForPageLoad(100);
			new Actions(driver).moveToElement(Utils.element("Reservation.New_Reservation_Method")).perform();
			Utils.selectBy("Reservation.New_Reservation_Method", "text", resvMap.get("PaymentMethod"));
			System.out.println("CASH-Reservation Method is Selected");
			logger.log(LogStatus.PASS, "Payment method is selected " + resvMap.get("PaymentMethod"));
			// Thread.sleep(2000);
			waitForSpinnerToDisappear(100);
			waitForPageLoad(100);

			// Selecting Book nOw Button
			Utils.WebdriverWait(100, "Reservation.New_Reservation_BookNowButton", "clickable");
			Utils.jsClick("Reservation.New_Reservation_BookNowButton");
			logger.log(LogStatus.PASS, "Selected Book Now Button ");
			// Thread.sleep(10000);
			waitForSpinnerToDisappear(100);
			waitForPageLoad(100);

			// Selecting Confirm Button
			if (isExists("Reservation.New_Reservation_Confirm_button")) {
				Utils.WebdriverWait(100, "Reservation.New_Reservation_Confirm_button", "clickable");
				Utils.click(Utils.element("Reservation.New_Reservation_Confirm_button"));
				logger.log(LogStatus.PASS, "Selected Confirm Button ");
				// Thread.sleep(5000);
				waitForSpinnerToDisappear(100);
				waitForPageLoad(100);
			}
			waitForPageLoad(100);
			Utils.WebdriverWait(100, "Reservation.create_res_confirmationNum", "presence");
			String ConfirmationNum = Utils.getText("Reservation.create_res_confirmationNum");
			System.out.println("Confirmation Num : " + ConfirmationNum);
			logger.log(LogStatus.PASS, "Landed in Resv Presentation Page: ");
			logger.log(LogStatus.PASS, "Confirmation Num : " + ConfirmationNum);
			// ExcelUtils.setCellData("Reservation", "Confirmation_Num",
			// iTestCaseRow, ConfirmationNum);
			/*
			 * ExcelUtils.setDataByRow(OR.getConfig("Path_ReservationData"),
			 * "Reservation", "createReservation", "ConfirmationNum",
			 * ConfirmationNum);
			 */

			if (Utils.isExists("Reservation.create_res_confirmationNum")) {
				System.out.println("Reservation Created Successfully with Confirmation Num: " + ConfirmationNum);
				logger.log(LogStatus.PASS,
						"Reservation Created Successfully.with Confirmation Num: " + ConfirmationNum);
			} else {
				System.out.println("Reservation Not Created Successfully ");
				logger.log(LogStatus.FAIL, "Reservation Not Created Successfully");
			}

			/*
			 * if (!writeDataPropFile("ConfirmationNum", ConfirmationNum)) {
			 * logger.log(LogStatus.FAIL,
			 * "Failed to write value into the properties file");
			 * System.out.println(
			 * "Failed to write value into the properties file"); }
			 */

			logger.log(LogStatus.PASS, "Reservation created and Validated");
			return ConfirmationNum;
		} catch (Exception e) {
			try {
				Alert alert = driver.switchTo().alert();
				String alertText = alert.getText();
				logger.log(LogStatus.FAIL, "Create Reservation  :: Failed " + alertText);
				logger.log(LogStatus.FAIL, extentLogger.addScreenCapture(ReportsClass.getScreenshot(driver, testName)));
				System.out.println("Alert data: " + alertText);
				alert.accept();
			} catch (NoAlertPresentException ex) {
				ex.printStackTrace();
			}
			Utils.takeScreenshot(driver, testName);
			logger.log(LogStatus.FAIL, "Reservation not created :: Failed " + e.getLocalizedMessage());
			logger.log(LogStatus.FAIL, "Exception occured in test due to:" + e);
			logger.log(LogStatus.FAIL, extentLogger.addScreenCapture(ReportsClass.getScreenshot(driver, testName)));
			throw (e);

		}
	}

}