public class SignInOut_Page extends BaseClass {

    public SignInOut_Page(WebDriver driver) {
		super(driver);
		// TODO Auto-generated constructor stub
	}
    
	/**
	 * <p>
	 * <b> This Method provides the code related to SignIn functionality.</b>
	 * @param  username  as Strings.
	 * @param  password  as Strings.
     * @param  validate parameter as boolean when validation required
	 * </p>
	 */
	public static void SignIn_Execute(int iTestCaseRow) throws Exception {
		
		Boolean validate=Boolean.valueOf(ExcelUtils.getCellData("User_Cred", "Validations", iTestCaseRow));
		String sUsername = ExcelUtils.getCellData("User_Cred", "UserName", iTestCaseRow);
		String sPassword = ExcelUtils.getCellData("User_Cred", "Password", iTestCaseRow);
		
        try {

        	if(validate)
        	{
        		Common_Functions.verifyTitle(OR.propertyFile(OR.Msg_File).getProperty("loginPageTitle"));
        		
        		Common_Functions.isDisplayed("username", "Username_Textbox");
        		Common_Functions.isDisplayed("password", "Password_Textbox");
        		Common_Functions.isDisplayed("signin", "SignIn_Button");
        		Common_Functions.isEnabled("username", "Username_Textbox");
        		Common_Functions.isEnabled("password", "Password_Textbox");
        		Common_Functions.isEnabled("signin", "SignIn_Button");
        	}
        	
            Utils.takeScreenshot(OR.signin);
            System.out.println("Sign in method started");
            
            model(iTestCaseRow);
            languageSelect(iTestCaseRow);

            Utils.implicitWait(30);
            Common_Functions.textBox("username", sUsername);
            Utils.Messages(" is entered in the Username text box", sUsername);

            Utils.implicitWait(30);
            Common_Functions.textBox("password", sPassword);
            Utils.Messages(" is entered in the Password text box", sPassword);

            Utils.implicitWait(30);
            Common_Functions.click("signin");
            Utils.Messages("", "Click action is performed on login button.");

            try {
                Utils.Assert(OR.propertyFile(OR.ElementProp_File).getProperty("signInValidation_Msg"), "Sign-In failed", "homeMsg",
                    "In Sign-In");
            } catch (Exception e) {
                HtmlReporter.eLog("Verify the Sign in ", "Expected-" + sUsername, "Actual-" + sUsername, "FAILED", "");
                TestngTest.tearDown();
            }
         

        } catch (Exception e) {

            HtmlReporter.eLog("Verify the Sign in", "Exception",
                "Class Utils | Method SignIn_Execute | Exception Des:" + e.getMessage(), "FAILED", "");

        }


    }

	/**
	 * <p>
	 * <b> This Method provides the code related to Sign Out functionality.</b>
     * @param  validate parameter as boolean when validation required
	 * </p>
	 */
    public static void SignOut_Execute(int iTestCaseRow) throws Exception {

    	Boolean validate=Boolean.valueOf(ExcelUtils.getCellData("User_Cred", "Validations", iTestCaseRow));
    	
        try {
          	if(validate)
        	{
        	
        		Common_Functions.isDisplayed("signout", "SignOut_Button");
        		Common_Functions.isEnabled("signout", "SignOut_Button");
        	
        	}

            Utils.implicitWait(30);
            Common_Functions.click("signout");
            Utils.Messages("", "Click action is performed on logout button");
            Utils.takeScreenshot(OR.signout);
            Thread.sleep(1000);

            //HtmlReporter.eLog("Verify the Sign-Out ", "Sign Out", "Sign Out", "PASSED", "");
            Reporter.log("Signout Action is successfully performed", true);
        } catch (Exception e) {

            HtmlReporter.eLog("Verify the Sign-Out", "Exception",
                "Class Utils | Method SignOut_Execute | Exception Des:" + e.toString(), "FAILED", "");

        }


    }

    /**
	 * <p>
	 * <b> This Method provides the code related to language selection functionality in the login form.</b>
     * @param  validate parameter as boolean when validation required
	 * </p>
	 */
    public static void languageSelect(int iTestCaseRow) throws Exception {
    	
    	Boolean validate=Boolean.valueOf(ExcelUtils.getCellData("User_Cred", "Validations", iTestCaseRow));
    	
        try {

        	if(validate)
        	{
        	
        		Common_Functions.isDisplayed("languageSelect", "Language_Dropdown");
        		Common_Functions.isEnabled("languageSelect", "Language_Dropdown");
        	
        	}

        	
            Utils.implicitWait(100);

            //Utils.WebdriverWait(100, "languageSelect", "presence");
            Common_Functions.selectBy("languageSelect", "value", "en_US");

            Utils.Messages("", "Click action is performed to select language option");
            Thread.sleep(1000);

            HtmlReporter.eLog("Verify language selection ", "language select", "language select", "PASSED", "");
            Reporter.log("Selected languae option", true);
        } catch (Exception e) {

            HtmlReporter.eLog("Verify language selection", "Exception",
                "Class Utils | Method languageSelect | Exception Des:" + e.getMessage(), "FAILED", "");

        }


    }
    
public static void model(int iTestCaseRow) throws Exception {
    	
    	Boolean validate=Boolean.valueOf(ExcelUtils.getCellData("User_Cred", "Validations", iTestCaseRow));
    	String model = ExcelUtils.getCellData("User_Cred", "Model", iTestCaseRow);
    	String sEnvironment = ExcelUtils.getCellData("User_Cred", "Env", iTestCaseRow);
    	
        try {

        	if(validate)
        	{
        		Common_Functions.isDisplayed("siteId", "Site_Dropdown");
        		Common_Functions.isEnabled("siteId", "Site_Dropdown");
        	}
        	
        	switch (sEnvironment) {
            case "dev":
            	if (model.equals("HUB")) 
            	{
            		Utils.WebdriverWait(500, "siteId", "presence");
            		Common_Functions.selectBy("siteId", "value", "E2ED");
            	}
            	else if (model.equals("HBEU"))
            	{
            		Utils.WebdriverWait(500, "siteId", "presence");
            		Common_Functions.selectBy("siteId", "value", "E2EDMK");
            	}
            	else if (model.equals("SHUB"))
            	{
            		Utils.WebdriverWait(500, "siteId", "presence");
            		Common_Functions.selectBy("siteId", "value", "E2EDSA");
            	}
        	
        	 break;
            /*
            case "qa":
            	if (model.equals("HUB")) 
            	{
            		Utils.WebdriverWait(500, "siteId", "presence");
            		Common_Functions.selectBy("siteId", "value", "E2ED");
            	}
            	else if (model.equals("HBEU"))
            	{
            		Utils.WebdriverWait(500, "siteId", "presence");
            		Common_Functions.selectBy("siteId", "value", "E2EDMK");
            	}
            	else if (model.equals("SHUB"))
            	{
            		Utils.WebdriverWait(500, "siteId", "presence");
            		Common_Functions.selectBy("siteId", "value", "E2EDSA");
            	}
            	
                break;
                */
        	}

            Utils.Messages("", "Click action is performed to select model option");
            Thread.sleep(1000);

            HtmlReporter.eLog("Verify Model selection ", "Model should be selected", "model selected", "PASSED");
            Reporter.log("Selected model option", true);
        } catch (Exception e) {

            HtmlReporter.eLog("Verify Model selection", "Exception","Class SignIn | Method model | Exception Des:" + e.getMessage(), "FAILED");
        }


    }
    


}