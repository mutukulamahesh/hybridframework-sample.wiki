public class Home_Page extends BaseClass {

    /**
     * <p>
     * <b> TODO : This Class provides the information related to Home tab in
     * Application. </b>
     * </p>
     * @param driver
     * @throws Exception
     */
    public Home_Page(final WebDriver driver) throws Exception {
        super(driver);
        // TODO Auto-generated constructor stub
    }

    /**
   	 * <p>
   	 * <b> This Method provides the code for Selecting Home Tab functionality.</b>
        * @param  validate parameter as boolean when validation required.
   	 * </p>
   	 */
    public static void HomeTab_Execute() throws Exception {
    	
        try {

            Log.info("Selected Home Tab");
            Common_Functions.selectTab("homepage", Utils.getMethodName());
            Utils.Messages("", "Landed Successfully in HomePage");
            Utils.takeScreenshot(OR.home);
            HtmlReporter.eLog("In Home Page ", "HomePage", "HomePage", "INFO");
            // Home_Validation();

        } catch (Exception e) {

            Utils.Messages(e.getMessage(), "Home tab not found ");
        }
    }

    /**
   	 * <p>
   	 * <b> This Method provides the code for Validating Home Tab functionality.</b>
        * @param  validate parameter as boolean when validation required.
   	 * </p>
   	 */
    public static void Home_Validation() throws Exception {
        String actual = Common_Functions.getText("homepage_validation");
        System.out.println("The popup message is : " + actual);
        Utils.Assert(OR.homeValidationExpected_Msg, OR.homeValidationError_Msg, "homepage_validation", "Verify the Home Page");

        Utils.takeScreenshot(OR.home);

    }
    
    /**
   	 * <p>
   	 * <b> This Method provides the code for Landing page Alerts in Home Tab .</b>
     * @param  validate parameter as boolean when validation required.
   	 * </p>
   	 */
    
    public static void LandingPage_Alerts(final String alert_name) throws Exception {
    	
        Common_Functions.selectTab("landingpage_settingBtn", "");
        Common_Functions.selectTab("landingpage_AlertsandNotif", "");
        
        
        

        Utils.implicitWait(60);
        BaseClass.driver.switchTo().activeElement();
        Thread.sleep(3000);

        Utils.implicitWait(60);

        List<WebElement> drpListItems = Common_Functions.elements("landingpage_AlertsNotifPanel");
        		//Utils.driver.findElements(Utils.locatorValue(OR.xpath, ".//*[@id='mytable']"));
        System.out.println("dropdown items" + drpListItems);
        for (WebElement temp : drpListItems) {
            System.out.println(temp.getText());
            if (temp.getText().trim().contains(String.valueOf("Resubmit"))) {
                switch (alert_name) {
                case "Resubmit":
                    Common_Functions.click("landingpage_AlertsNotif_Resubmit");
                    Common_Functions.click("landingpage_AlertsNotif_Submit");
                    break;
                case "Approved":
                    Common_Functions.click("landingpage_AlertsNotif_Approved");
                    Common_Functions.click("landingpage_AlertsNotif_Submit");
                    break;
                case "Near review 1st":
                	
                	Common_Functions.click("landingpage_AlertsNotif_Near");
                    Common_Functions.click("landingpage_AlertsNotif_Submit");
                    break;
                }
            }
        }
        Thread.sleep(3000);

    }
    
    /**
   	 * <p>
   	 * <b> This Method provides the code for Customer search functionality.</b>
     * @param  validate parameter as boolean when validation required.
   	 * </p>
   	 */
    
    public static void customerSearch(int iTestCaseRow) {

        try {
/*
            Utils.WebdriverWait(300, "landingpage_searchBtn", "visible");
            Common_Functions.mouseHover("landingpage_searchBtn");
            System.out.println("Found Search Box");
           // Thread.sleep(3000);
            Utils.WebdriverWait(500, "landingpage_searchInput", "visible");
            Common_Functions.mouseHover("landingpage_searchBtn");
            //Thread.sleep(3000);
            Utils.WebdriverWait(600, "landingpage_searchInput", "presence");
            Common_Functions.click("landingpage_searchInput");
            //Utils.WebdriverWait(300, "landingpage_searchInput", "presence");
            Common_Functions.textBox("landingpage_searchInput", ExcelUtils.getCellData("Customer", "Cust_Search", iTestCaseRow));
            Common_Functions.click("landingpage_searchBtn");
            Thread.sleep(3000);
            
           */
        	
       
            /*
            WebElement element = BaseClass.driver.findElement(By.id("searchCustomers"));
            Actions builder = new Actions(BaseClass.driver);
            builder.moveToElement(element).build().perform();
            WebElement element1 = BaseClass.driver.findElement(By.id("searchTextForCustomer"));
            JavascriptExecutor executor = (JavascriptExecutor)driver;
            executor.executeScript("arguments[0].click();", element1);
            Common_Functions.textBox("landingpage_searchInput", ExcelUtils.getCellData("Customer", "Cust_Search", iTestCaseRow));
            executor.executeScript("arguments[0].click();", element);
            Thread.sleep(3000);
            */
            
        	String Cust_Search = ExcelUtils.getCellData("Home", "Cust_Search", iTestCaseRow);
        	
        	WebElement element = BaseClass.driver.findElement(By.id("searchCustomers"));
            Actions builder = new Actions(BaseClass.driver);
            builder.moveToElement(element).build().perform();
            Common_Functions.remoteDriver("searchTextForCustomer",Cust_Search);
        	element.click();
        	 
        	Thread.sleep(3000);
        	Common_Functions.click("customerSearchSelect");

        	
        	
            /*
            
            String text= Common_Functions.getText("customerSearchPanelValidation");
            if(text.equals(ExcelUtils.getCellData("Validations", "CustSearchPanel", iTestCaseRow)))
            {
            	HtmlReporter.eLog("In Customer Search Panel", "Customer Search Panel", "Customer Search Panel", "PASSED");
            }
            else
            {
            	HtmlReporter.eLog("In Customer Search Panel", "Customer Search Panel", " Not in Customer Search Panel", "FAILED");
            	TestngTest.tearDown();
            }
            
            Thread.sleep(3000);
            HtmlReporter.eLog("In customerSearch", "customerSearch", "customerSearch", "PASSED", "");
*/
        } catch (Exception e) {

            e.printStackTrace();
        }
    }