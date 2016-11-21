/**
 * ''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
 *
 * @Script Name : NewTest
 * @Script Description : This Class provides code writing Test Scripts
 * @Script Author : CARM Testing Team
 * @Testcases Covered :
 * @CreationDate : 29-08-2016
 * @Last Updated Date : 29-08-2016
 * @Pre-Requisite :
 * @Libraries : Selenium WebDriver, Java
 * @Modification :
 * @Description:
 * @Remarks :
 *          '''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
 *          '''''''''
 */

/*
 * COPYRIGHT. HSBC HOLDINGS PLC 2016. ALL RIGHTS RESERVED.
 *
 * This software is only to be used for the purpose for which it has been
 * provided. No part of it is to be reproduced, disassembled, transmitted,
 * stored in a retrieval system nor translated in any human or computer
 * language in any way or for any other purposes whatsoever without the prior
 * written consent of HSBC Holdings plc.
 */
package testCases;


import org.testng.annotations.Test;

import ApplicationModules.BaseClass;
import ApplicationModules.Home_Action;
import ApplicationModules.SignInOut_Action;
import ObjectRepositories.OR;
import Reports.HtmlReporter;
import Reports.ReportHeader;
import utility.ExcelUtils;
import utility.Log;
import utility.ResultWrite;
import utility.Utils;

/**
 * <p>
 * <b> TODO : This Class Hold the TestCase </b>
 * </p>
 */
public class NewTest extends TestngTest {
    @Test(priority = 1)
    public void Test_E2E_Sanity() throws Exception {

        // ***********************************************************************************************************************************************
        String testClassName = Utils.getClassName();
        String methodName = Utils.getMethodName();
        String testName = Utils.getClassName() + "@" + Utils.getMethodName();
        ReportHeader.getTestName(methodName, testClassName);
        HtmlReporter.getTestName(methodName, testName);
        ReportHeader.StartUp();
        // ***********************************************************************************************************************************************
        ExcelUtils.setExcelFile(OR.Path_TestData + testClassName + ".xlsx");
        this.iRowCount = ExcelUtils.getRowCount("Sheet1");

        for (int iTCR = 2; iTCR <= this.iRowCount; iTCR++) {
            this.iTestCaseRow = iTCR;
            this.bExecute = ExcelUtils.getCellData("Sheet1", "RunMode", this.iTestCaseRow);
            this.sBrowserName = ExcelUtils.getCellData("Sheet1", "Browser", this.iTestCaseRow);
            this.smodelName = ExcelUtils.getCellData("Customer", "Model", this.iTestCaseRow);
            if (this.bExecute.equalsIgnoreCase("YES")) {
                int iTdr = this.iTestCaseRow - 1;
                HtmlReporter.eLog("Row_Data : " + iTdr, "Browser Name: " + this.sBrowserName, "Model Name: " + this.smodelName,
                    "INFO", "HEADER");
                // Getting data from testdata sheet
                this.sBrowserName = ExcelUtils.getCellData("S" + "heet1", "Browser", this.iTestCaseRow);
                this.sUsername = ExcelUtils.getCellData("Sheet1", "UserName", this.iTestCaseRow);
                this.sPassword = ExcelUtils.getCellData("Sheet1", "Password", this.iTestCaseRow);

                // Launch browser
                System.out.println("Intiating Browser...");

                this.driver = Utils.OpenBrowser(this.sBrowserName);
                Utils.navigatePage(OR.ParentURL);
                new BaseClass(this.driver, testClassName);

                try {
                    Utils.takeScreenshot(this.driver, testClassName);

                    SignInOut_Action.SignIn_Execute(this.sUsername, this.sPassword);
                    Home_Action.HomeTab_Execute();

                    // Home_Action.Home_DropDown();
                    // Thread.sleep(3000);

                    // SignInOut_Action.SignOut_Execute();


                    if (BaseClass.bResult == true) {

                        ResultWrite.resultTrue(this.iTestCaseRow, methodName, this.bExecute, "ResultSanity", "Sheet1");

                    } else {
                        throw new Exception("Test Case Failed because of Verification");
                    }
                } catch (Exception e) {

                    ResultWrite.resultFalse(this.iTestCaseRow, methodName, this.bExecute, "ResultSanity", "Sheet1");

                    Utils.takeScreenshot(this.driver, testClassName);
                    Log.error(e.getMessage());
                    throw (e);
                }

            } else if (this.bExecute.equalsIgnoreCase("NO")) {

                ResultWrite.runNo(this.iTestCaseRow, methodName, this.bExecute, "ResultSanity", "Sheet1");
            }
        }
    }

}