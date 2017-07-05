public class OR {

	/**
	 * <p>
	 * <b> This Method provides the code related to Properties file genaration.</b>
	 * @param  propertyFile  as Strings.
	 * </p>
	 */
    public static Properties propertyFile(final String propertyFile) {


        String workingDir = System.getProperty("user.dir");
        File file = new File(workingDir + propertyFile);
        FileInputStream fileInput = null;
        try {
            fileInput = new FileInputStream(file);
        } catch (FileNotFoundException e) {
            e.printStackTrace();
        }
        Properties prop = new Properties();

        // load properties file
        try {
            prop.load(fileInput);
        } catch (IOException e) {
            e.printStackTrace();
        }

        return prop;
        
        /*
        Properties prop = new Properties();

        // load properties file
        try {
            prop.load(OR.class.getClassLoader().getResourceAsStream(propertyFile));
        } catch (IOException e) {
            e.printStackTrace();
        }

        return prop;
        */

    }
    
    /**
	 * <p>
	 * <b> This Method provides the code related to locator generation.</b>
	 * @param  propertyFile  as Strings.
	 * </p>
	 */
    public static By getLocator(final String ElementName) throws Exception {
        // Read value using the logical name as Key
        String locator = propertyFile(OR.ElementProp_File).getProperty(ElementName);
        // Split the value which contains locator type and locator value
        String locatorType = locator.split(":")[0];
        String locatorValue = locator.split(":")[1];
        // Return a instance of By class based on type of locator
        if (locatorType.toLowerCase().equals("id")) {
            return By.id(locatorValue);
        } else if (locatorType.toLowerCase().equals("name")) {
            return By.name(locatorValue);
        } else if ((locatorType.toLowerCase().equals("classname")) || (locatorType.toLowerCase().equals("class"))) {
            return By.className(locatorValue);
        } else if ((locatorType.toLowerCase().equals("tagname")) || (locatorType.toLowerCase().equals("tag"))) {
            return By.className(locatorValue);
        } else if ((locatorType.toLowerCase().equals("linktext")) || (locatorType.toLowerCase().equals("link"))) {
            return By.linkText(locatorValue);
        } else if (locatorType.toLowerCase().equals("partiallinktext")) {
            return By.partialLinkText(locatorValue);
        } else if ((locatorType.toLowerCase().equals("cssselector")) || (locatorType.toLowerCase().equals("css"))) {
            return By.cssSelector(locatorValue);
        } else if (locatorType.toLowerCase().equals("xpath")) {
            return By.xpath(locatorValue);
        } else {
            throw new Exception("Locator type '" + locatorType + "' not defined!!");
        }
    }


    // ******************************************************************************************************************************************************************************
    // @@@@@ Common Objects @@@@@
    // ******************************************************************************************************************************************************************************

    public static final String IE = "Drivers\\IEDriverServer.exe";
    public static final String Chrome = "Drivers\\chromedriver.exe";
    public static final String ParentURL = "http://hkl104300.hk.hsbc/carm-di/resources/html/LandingPage.html";
    public static final String URL = "http://hkl104300.hk.hsbc/carm-di/resources/html/LandingPage.html";
    public static final String Path_TestData = "testData\\";
    public static final String File_TestData = "TestData.xlsx";
    public static final String result_TestData = "result.xlsx";
    public static final String CustomerCreate_TestData = "CustomerCreate.xlsx";
    public static final String ElementProp_File = "\\src\\ObjectRepositories\\objectmap.properties";
    public static final String Msg_File = "\\src\\ObjectRepositories\\messages.properties";
    
    public static final String Test_Result = "test_results.htm";
    public static final int imp_wait = 30;
    public static final String hsbc_logo = "logo\\hsbc.gif";

    // Test Data Sheet Coloumns

    public static String Sheet_Sanity = "Sheet1";
    public static String Sheet_Customer = "Customer";
    public static String id = "id";
    public static String name = "name";
    public static String xpath = "xpath";
    public static String classname = "className";


    // ***********************************************************************************************************************************************************
    // @@@@@ ScreenShots Paths & Objects @@@@@
    // *********************************************************************************************************************************************************

    public static final String Path_ScreenShot = "screenshots\\";

    public static String home = "Home_Tab";
    public static String customer = "Customer_Tab";
    public static String customer_TR = "Customer_TR";
    public static String signin = "Sign_In";
    public static String signout = "Sign_Out";
    public static String reports = "Reports";
    public static String correspondence = "Correspondence_Tab";
    public static String creditAppln = "Credit_Application_Tab";
    public static String system = "System_Tab";

    public static String ChildWindow1 = "childwindow1";
    public static String ChildWindow2 = "childWindow2";