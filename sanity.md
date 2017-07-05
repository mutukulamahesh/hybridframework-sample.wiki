public class TC_Sanity extends TestngTest {
	@Test(priority = 1) // , retryAnalyzer = FailedTestCasses.class
    public void Test_E2E_Sanity() throws Exception {

        // ***********************************************************************************************************************************************
        String testClassName = Utils.getClassName();
        String methodName = Utils.getMethodName();
        String testName = Utils.getClassName() + "@" + Utils.getMethodName();
        Log.startTestCase(testClassName);

        ReportHeader.getTestName(methodName, testClassName);
        HtmlReporter.getTestName(methodName, testName);
        ReportHeader.StartUp();
        // *************************************************************************
        // **********************************************************************
        //ExcelUtils.setExcelFile(OR.Path_TestData + "TestData" + ".xlsx");
        this.iRowCount = ExcelUtils.getRowCount("User_Cred");

        for (int iTCR = 2; iTCR <= this.iRowCount; iTCR++) {
            this.iTestCaseRow = iTCR;	
          //  ExcelUtils.setExcelFile(OR.Path_TestData + "TestData" + ".xlsx");
            this.bExecute = ExcelUtils.getCellData("User_Cred", "RunMode", this.iTestCaseRow);
            this.sBrowserName = ExcelUtils.getCellData("User_Cred", "Browser", this.iTestCaseRow);
            this.sEnvironment = ExcelUtils.getCellData("User_Cred", "Env", this.iTestCaseRow);
            String model = ExcelUtils.getCellData("User_Cred", "Model", this.iTestCaseRow);
            
            if (this.bExecute.equalsIgnoreCase("YES")) {
                int iTdr = this.iTestCaseRow - 1;
                HtmlReporter.eLog("Row_Data : " + iTdr, "Browser Name: " + this.sBrowserName, "Environment: " + this.sEnvironment+" &  "+"Model :"+model,"INFO", "HEADER");
                
                // Launch browser
                System.out.println("Intiating Browser...");

                this.driver = Utils.OpenBrowser(this.sBrowserName);
               // Utils.navigatePage(OR.propertyFile(OR.Property_File).getProperty("URL"));
                Utils.gotoPage(sEnvironment);
                new BaseClass(this.driver);

                try {
                	
                	HtmlReporter.eLog("Test Case Started", "Test Class is: "+testClassName, "Test Method is: "+methodName,"INFO");
                    Utils.takeScreenshot(this.driver, testClassName);
                    
                    SignInOut_Page.SignIn_Execute(iTestCaseRow);
                    
                    //Multicontext.multiContext(iTestCaseRow);
                    
                    SignInOut_Page.SignOut_Execute(iTestCaseRow);
                    
                    
                    if (BaseClass.bResult == true) {	

                        ResultWrite.resultTrue(this.iTestCaseRow, methodName, this.bExecute, "ResultSanity", "User_Cred");

                    } else {
                        throw new Exception("Test Case Failed because of Verification");
                    }
                } catch (Exception e) {

                    ResultWrite.resultFalse(this.iTestCaseRow, methodName, this.bExecute, "ResultSanity", "User_Cred");

                    Utils.takeScreenshot(this.driver, testClassName);
                    Log.error(e.getMessage());
                    throw (e);
                }

            } else if (this.bExecute.equalsIgnoreCase("NO")) {

                ResultWrite.runNo(this.iTestCaseRow, methodName, this.bExecute, "ResultSanity", "User_Cred");
            }
        }
    }

}