public class ReportHeader {
    public static int iReadCurrMasterSheetRowno = 0;
    public static String vTestCaseFStatus = "";
    public static String vTestCasePStatus = "";
    public static String sTCFound = "NO";
    public static String sModTCFound = "NO";
    static String testcase, methodName;
    public static int passed, failed, skipped;
    public static long duration;

    /**
	 * <p>
	 * <b> This Method provides the code related to Start the Report engine for HTML Report  generation.</b>
	 * </p>
	 */
    public static void StartUp() throws Exception {

        System.out.println("==================================================================================");
        System.out.println("Selenium -A cross browser test automation framework");
        System.out.println("Point of Contact: Carm Testing Team");
        System.out.println("Version: 1.0");
        System.out.println("==================================================================================");
        System.out.println(
            "Executed by user:" + System.getProperty("user.name") + " on machine " + System.getProperty("os.name") + " [version :"
                + System.getProperty("os.version") + "] which has JRE " + System.getProperty("java.version") + " installed.");
        File file = new File(Config.FilePath);
        File Inputfolder = new File(Config.InputFilePath);
        if (!Inputfolder.exists()) {
            JOptionPane.showMessageDialog(null, String.valueOf(Config.InputFilePath)
                + " doesn't exist, hence cannot proceed ahead! please create the folder and put the input excel sheet inside it");
            System.exit(0);
        } else {
            System.out.println(String.valueOf(Config.InputFilePath) + " : Folder exists..");
        }
        if (!file.exists()) {
            JOptionPane.showMessageDialog(null,
                String.valueOf(Config.FilePath + ReportHeader.testcase + ".xlsx") + " doesn't exist, hence cannot proceed ahead!");
            System.exit(0);
        } else {
            System.out.println(String.valueOf(Config.FilePath + ReportHeader.testcase + ".xlsx") + " : File exists..");
        }
        File Outputfolder = new File(Config.OutputFilePath);
        if (!Outputfolder.exists()) {
            if (!Outputfolder.mkdir()) {
                System.out.println("Failed to create directory! [ " + Config.OutputFilePath + "]");
            }
        } else {
            System.out.println(String.valueOf(Config.OutputFilePath) + " : Folder exists..");
        }
        ReportHeader.ResultProcessor();
    }

    public static void getTestName(final String methodName, final String testcase) {
        ReportHeader.testcase = testcase;
        ReportHeader.methodName = methodName;
    }

    public static void testSummary(final int passed, final int skipped, final int failed, final long duration) {
        ReportHeader.passed = passed;
        ReportHeader.failed = failed;
        ReportHeader.skipped = skipped;
        ReportHeader.duration = duration;

    }

    public static void ResultProcessor() throws IOException {
        String testcaseName = ReportHeader.testcase;
        String module = ReportHeader.methodName;

        System.out.println("Testname: " + testcaseName + " " + "Methodname: " + module);


        ReportHeader.CreateFolder("UIScreens");
        ReportHeader.CreateFolder(testcaseName);
        HtmlReporter.eLog("", "", "", "", "HEADER");

        HtmlReporter.eLog(module, "", "", "INFO", "ACTION");
        HtmlReporter.eLog("STEP", "EXPECTED", "ACTUAL", "RESULT", "RESULT");


    }

    /**
	 * <p>
	 * <b> This Method provides the code for creating a folder.</b>
	 * @param  FolderName  as Strings.
	 * </p>
	 */
    public static void CreateFolder(final String vFolderName) {
        File file = new File(String.valueOf(Config.OutputFilePath) + vFolderName + "_" + getDate());
        if (!file.exists() && !file.mkdir()) {
            System.out.println("Failed to create directory! [ " + Config.OutputFilePath + vFolderName + "-" + getDate() + "]");
        }
    }

    /**
	 * <p>
	 * <b> This Method provides the code related to generate system Date.</b>
	 * </p>
	 */
    public static String getDate() {
        String timeZone = "IST";
        Date date = new Date();
        SimpleDateFormat format = new SimpleDateFormat("dd-MM-yyyy");
        format.setTimeZone(TimeZone.getTimeZone(timeZone));
        return format.format(date);
    }

    /**
	 * <p>
	 * <b> This Method provides the code related to ScreenShot  generation.</b>
	 * </p>
	 */
    public static void takeScreenshot(final String name) throws Exception {
        try {
            File scrFile = ((TakesScreenshot) Utils.driver).getScreenshotAs(OutputType.FILE);
            FileUtils.copyFile(scrFile, new File(Config.vScreenShotpath + name + ".png"));
        } catch (Exception e) {
            HtmlReporter.eLog("Class Utils | Method takeScreenshot | Exception", Utils.getMethodName(), e.getMessage(), "FAILED");
            Log.error("Class Utils | Method takeScreenshot | Exception Des:" + e.getMessage());
            throw new Exception();
        }
    }


}