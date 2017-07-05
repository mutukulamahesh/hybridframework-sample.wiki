public class TestngTest {

    WebDriver driver;
    protected static String className;

    protected int iTestCaseRow, iRowCount;
    String bExecute;
    String sUsername, sPassword, sBrowserName, smodelName, sTestDataPath, customer_id,sEnvironment;
    Boolean signin_val = false,signout_val = false;


    @BeforeMethod
    public void beforeMethod() throws Exception {

        DOMConfigurator.configure("log4j.xml");
        ExcelUtils.setExcelFile(OR.Path_TestData + "TestData" + ".xlsx");
        // Log.startTestCase(BaseClass.classname);
        System.out.println("Opening Excel Sheet");
    }


    @AfterMethod
    public static void tearDown() throws InterruptedException {
        // Thread.sleep(2000);
        Log.endTestCaseName("");
        System.out.println("Closing Application...");
        System.out.println("***********************************************");
        System.out.println("***********************************************");

        // BaseClass.driver.close();
        BaseClass.driver.quit();

    }


}