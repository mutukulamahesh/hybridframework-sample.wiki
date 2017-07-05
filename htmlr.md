public class HtmlReporter {
    public static String sDesiredFileName = "";
    static String testcaseName = ReportHeader.testcase;
    static String module = ReportHeader.methodName;

    /**
	 * <p>
	 * <b> This Method provides the code related to HTML Report  generation.</b>
	 * </p>
	 */
    @SuppressWarnings("unused")
    public static void GenerateHTMLReport() throws Exception {
        try {
            BufferedReader txtfile =
                new BufferedReader(new FileReader(String.valueOf(Config.OutputFilePath) + HtmlReporter.testcaseName + "_"
                    + ReportHeader.getDate() + "\\" + HtmlReporter.testMethod + "_donotdeletethis.txt"));
            FileOutputStream htmlfile = new FileOutputStream(new File(String.valueOf(Config.OutputFilePath)
                + HtmlReporter.testcaseName + "_" + ReportHeader.getDate() + "\\" + HtmlReporter.testMethod + "_HTML_Result.html"));
            PrintStream printhtml = new PrintStream(htmlfile);
            String[] txtbyLine = new String[5000];
            String temp = "";
            String txtfiledata = "";
            String htmlheader =
                "<html><head><style type='text/css'><!--body, td, th, div {  font-family: Verdana, Helvetica, sans-serif; font-size: 11px;}body{  background-color: #CCCCCC;--> #list, .show {display: none; }.hide:focus + .show {display: inline; }.hide:focus { display: none; }.hide:focus ~ #list { display:block; } </style><table   border='0' cellpadding='10' cellspacing='0' bgcolor='#FFFFFF' style='height: 0%; width: 100%;  border: 3px solid #666666;'><tr><td valign='top'><img src='C:\\sandbox\\workspace\\CFC_Selenium_Automation\\reports\\hsbc.gif' alt='www.hsbc.com' width='146' height='56'</td></tr><tr><td align='center'  valign='top'><table width='100%'  border='0' cellspacing='0' cellpadding='5'></table><table   border='0' cellpadding='10' cellspacing='0' bgcolor='#d5efff' style='height: 0%; width: 100%;  border: 3px solid #666666;'><tr><td>Username : "
                    + System.getProperty("user.name") + "</td></tr><tr><td>MachineName : "
                    + InetAddress.getLocalHost().getHostName() + "</td></tr><tr><td>OS Name : " + System.getProperty("os.name")
                    + " [version :" + System.getProperty("os.version") + "]" + " </td></tr><tr><td>JAVA : "
                    + System.getProperty("java.version")
                    + "</td></tr></table><table width='100%' border='0' cellpadding='5' cellspacing='1'><tr><td width='100%' style='font-weight: bold;    color: #FFFFFF;       vertical-align: middle;       background-color: #5190CC;    height: 25px;    font-size: 15px;'>CARM Automation Results </td></tr></td></tr>";
            htmlheader =
                String.valueOf(htmlheader) + "<title>Selenium v1.0  [Designers PoC: CARM Testing Team (Mahesh Kumar)]</title>";
            htmlheader = String.valueOf(htmlheader) + "</head><body>";
            String htmlfooter =
                "<footer><div><span>CARM Testing Team, </span><span><a href='http://www.hsbc.com'>HSBC</a></span><div style='text-align: center'> <span >Copyright HSBC, 2016 </span></div></div></footer></body></html>";
            int linenum = 0;
            while ((txtfiledata = txtfile.readLine()) != null) {
                txtbyLine[linenum] = txtfiledata;
                ++linenum;
            }
            int i = 0;
            while (i < linenum) {
                if (i == 0) {
                    txtbyLine[0] = temp = String.valueOf(htmlheader) + txtbyLine[0];
                }
                if (linenum == i + 1) {
                    txtbyLine[i] = temp = String.valueOf(txtbyLine[i]) + htmlfooter;
                }
                printhtml.println(txtbyLine[i]);
                ++i;
            }
            printhtml.close();
            htmlfile.close();
            txtfile.close();
        } catch (Exception e) {
            System.out.println(
                "Oops! Something went wrong in eLog (HTML Reporter), make sure that HTMLfolder/donotdeletethis.txt exists inside Output Folder");
        }


        // Report_Mail.execute(HtmlReporter.testMethod + "_HTML_Result.html",
        // HtmlReporter.testcaseName);

    }

    static String testClass;
    static String testMethod;

    public static void getTestName(final String methodName, final String testcase) {
        HtmlReporter.testClass = testcase;
        HtmlReporter.testMethod = methodName;
    }

    public static void eLog(final String vStep, final String vExpected, final String vActual, final String vStatus)
        throws IOException {
        HtmlReporter.eLog(vStep, vExpected, vActual, vStatus, HtmlReporter.sDesiredFileName);
    }

    /**
	 * <p>
	 * <b> This Method provides the code related to printing logs for HTML Report.</b>
	 * @param  Step  Expected Value, Actual value, Status  as Strings.
	 * </p>
	 */
    @SuppressWarnings("unused")
    public static void eLog(final String vStep, final String vExpected, final String vActual, String vStatus, final String Header) {
        SimpleDateFormat dateFormat = new SimpleDateFormat("yyyy/MM/dd HH:mm:ss");
        Date date = new Date();
        try {
            String filename = String.valueOf(Config.OutputFilePath) + HtmlReporter.testcaseName + "_" + ReportHeader.getDate()
                + "\\" + HtmlReporter.testMethod + "_donotdeletethis.txt";
            FileWriter fw = new FileWriter(filename, true);
            BufferedWriter out = new BufferedWriter(fw);
            if (vStatus.equalsIgnoreCase("INFO") || vStatus.equalsIgnoreCase("WARNING") || vStatus.equalsIgnoreCase("RESULT")) {
                if (Header.equalsIgnoreCase("HEADER")) {
                    vStatus = "";
                    out.write(
                        "<table bgcolor='#b3defff' width='100%' style='color: #000000' ><tr><td width='25%' style='font-weight:bold'>"
                            + vStep + "</td><td width='25%' style='font-weight:bold'>" + vExpected
                            + "</td><td width='25%' style='font-weight:bold'>" + vActual
                            + "</td><td width='10%' style='font-weight:bold'>"
                            + "</td><td width='15%' style='font-weight:bold'></td></tr></table> ");
                }

                else if (Header.equalsIgnoreCase("ACTION")) {
                    vStatus = "";
                    out.write(
                        "<a href='#' class='hide'><table bgcolor='#979ea0' width='100%' style='color: #000000' ><tr><td width='25%' style='font-weight:bold'>"
                            + vStep + "</td><td width='25%'>" + vExpected + "</td><td width='25%'>" + vActual
                            + "</td><td width='10%'>" + vStatus + "</td><td width='15%' style='font-weight:bold'>"
                            + Utils.getDateAsString() + "</td></tr></table></a> ");

                } else if (Header.equalsIgnoreCase("RESULT")) {
                    out.write(
                        "<table bgcolor='#2196f3' width='100%' style='color: #000000' ><tr><td width='25%' style='font-weight:bold'>"
                            + vStep + "</td><td width='25%' style='font-weight:bold'>" + vExpected
                            + "</td><td width='25%' style='font-weight:bold'>" + vActual
                            + "</td><td width='10%' style='font-weight:bold'>" + vStatus
                            + "</td><td width='15%' style='font-weight:bold'>" + "Execution Date/Time" + "</td></tr></table> ");
                } else {
                    out.write("<table bgcolor='#d5efff' width='100%' style='color: #0000FF' ><tr><td width='25%'>" + vStep
                        + "</td><td width='25%'>" + vExpected + "</td><td width='25%'>" + "" + "</td><td width='10%'>" + vStatus
                        + "</td><td width='15%'>" + Utils.getDateAsString() + "</td></tr></table> ");
                }
            }
            if (vStatus.equalsIgnoreCase("FAILED")) {
                Date date1 = new Date();
                SimpleDateFormat sdf = new SimpleDateFormat("MMddyyyyhmmss");
                HtmlReporter.sDesiredFileName = sdf.format(date1);

                try {
                    ReportHeader.takeScreenshot(HtmlReporter.sDesiredFileName);
                    String screenshotLink = Config.vScreenShotLink + HtmlReporter.sDesiredFileName + ".png";
                    System.out.println("SCREEN CAPTURED : " + screenshotLink);
                    out.write("<table bgcolor='#d5efff' width='100%' style='color: #ff0000' ><tr><td width='25%'>" + vStep
                        + "</td><td width='25%'>" + vExpected + "</td><td width='25%'>" + vActual + "<a href=" + screenshotLink
                        + " target='_blank'><img src=" + screenshotLink
                        + " width='100' height='30'   alt='Click to maximize'></a></td><td width='10%'>" + vStatus
                        + "</td><td width='15%'>" + Utils.getDateAsString() + "</td></tr></table> ");
                } catch (Exception e) {
                    out.write("<table bgcolor='#d5efff' width='100%' style='color: #ff0000' ><tr><td width='25%'>" + vStep
                        + "</td><td width='25%'>" + vExpected + "</td><td width='25%'>" + vActual + "</td><td width='10%'>"
                        + vStatus + "</td><td width='15%'>" + Utils.getDateAsString() + "</td></tr></table> ");
                }
            }
            if (vStatus.equalsIgnoreCase("PASSED")) {
            	if (Header.equalsIgnoreCase("INFO") || Header.equalsIgnoreCase("WARNING") || Header.equalsIgnoreCase("RESULT")) {
            		out.write("<table bgcolor='#d5efff' width='100%' style='color: #0000FF' ><tr><td width='25%'>" + vStep
                            + "</td><td width='25%'>" + vExpected + "</td><td width='25%'>" + vActual + "</td><td width='10%'>" + vStatus
                            + "</td><td width='15%'>" + Utils.getDateAsString() + "</td></tr></table> ");
            	}
                out.write("<table bgcolor='#d5efff' width='100%' style='color: #04B404' ><tr><td width='25%'>" + vStep
                    + "</td><td width='25%'>" + vExpected + "</td><td width='25%'>" + vActual + "</td><td width='10%'>" + vStatus
                    + "</td><td width='15%'>" + Utils.getDateAsString() + "</td></tr></table> ");
            }
            out.newLine();
            out.flush();
            fw.close();
            HtmlReporter.GenerateHTMLReport();
        } catch (Exception e) {
            System.out.println(
                "Oops! Something went wrong in eLog (HTML REporter), make sure that HTMLfolder/donotdeletethis.txt exists inside Output Folder.");
        }
    }
}