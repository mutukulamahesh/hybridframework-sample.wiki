public class ResultWrite extends BaseClass {

    /**
     * <p>
     * <b> TODO : Insert description of the method's responsibility/role. </b>
     * </p>
     *
     * @param driver
     * @throws Exception
     */
    public ResultWrite(final WebDriver driver) throws Exception {
        super(driver, Utils.getClassName());

        // TODO Auto-generated constructor stub
    }


    public static void excelSheet(final String SheetName) throws Exception {
        try {

            ExcelUtils.setExcelFile(OR.Path_TestData + SheetName);

        } catch (Exception e) {
            Log.error("Class Utils | Method excelSheet | Exception Des:" + e.getMessage());
            e.printStackTrace();
        }

    }

    public static void resultTrue(final int iTestCaseRow, final String methodName, final String bExecute, final String SheetName,
        final String parentSheet) throws Exception {
        try {
            // String Date = Utils.SysDate("yyyy-MM-dd_hh:mm");
            // System.out.println("Date :" + Date);

            String sTestcaseName = ExcelUtils.getCellData(parentSheet, "TestCaseName", iTestCaseRow);


            excelSheet(OR.result_TestData);
            // ExcelUtils.setCellData("Sheet1", "Result", iTestCaseRow,
            // "Pass");
            ExcelUtils.setCellData(SheetName, "TestCaseName", iTestCaseRow, sTestcaseName);
            ExcelUtils.setCellData(SheetName, "TestName", iTestCaseRow, methodName);
            ExcelUtils.setCellData(SheetName, "RunMode", iTestCaseRow, bExecute);
            ExcelUtils.setCellData(SheetName, "Result", iTestCaseRow, "Pass");
            ExcelUtils.setCellData(SheetName, "Date", iTestCaseRow, Utils.SysDate("yyyy-MM-dd_hh:mm a"));


        } catch (Exception e) {
            Log.error("Class Utils | Method resultTrue | Exception Des:" + e.getMessage());
            e.printStackTrace();
        }

    }

    public static void resultFalse(final int iTestCaseRow, final String methodName, final String bExecute, final String SheetName,
        final String parentSheet) throws Exception {
        try {


            String sTestcaseName = ExcelUtils.getCellData(parentSheet, "TestCaseName", iTestCaseRow);

            excelSheet(OR.result_TestData);
            // ExcelUtils.setCellData("Sheet1", "Result", iTestCaseRow,
            // "Fail");
            ExcelUtils.setCellData(SheetName, "TestCaseName", iTestCaseRow, sTestcaseName);
            ExcelUtils.setCellData(SheetName, "TestName", iTestCaseRow, methodName);
            ExcelUtils.setCellData(SheetName, "RunMode", iTestCaseRow, bExecute);
            ExcelUtils.setCellData(SheetName, "Result", iTestCaseRow, "Fail");
            ExcelUtils.setCellData(SheetName, "Date", iTestCaseRow, Utils.SysDate("yyyy-MM-dd_hh:mm a"));

        } catch (Exception e) {
            Log.error("Class Utils | Method resultFalse | Exception Des:" + e.getMessage());
            e.printStackTrace();
        }

    }

    public static void runNo(final int iTestCaseRow, final String methodName, final String bExecute, final String SheetName,
        final String parentSheet) throws Exception {
        try {
            String sTestcaseName = ExcelUtils.getCellData(parentSheet, "TestCaseName", iTestCaseRow);

            excelSheet(OR.result_TestData);
            // ExcelUtils.setCellData("Sheet1", "Result", iTestCaseRow,
            // "NoExe");
            ExcelUtils.setCellData(SheetName, "TestCaseName", iTestCaseRow, sTestcaseName);
            ExcelUtils.setCellData(SheetName, "TestName", iTestCaseRow, methodName);
            ExcelUtils.setCellData(SheetName, "RunMode", iTestCaseRow, bExecute);
            ExcelUtils.setCellData(SheetName, "Result", iTestCaseRow, "NoExe");
            ExcelUtils.setCellData(SheetName, "Date", iTestCaseRow, Utils.SysDate("yyyy-MM-dd_hh:mm a"));


        } catch (Exception e) {
            Log.error("Class Utils | Method runNo | Exception Des:" + e.getMessage());
            e.printStackTrace();
        }

    }

}
