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

import org.apache.log4j.xml.DOMConfigurator;
import org.openqa.selenium.WebDriver;
import org.testng.annotations.AfterMethod;
import org.testng.annotations.BeforeMethod;

import ApplicationModules.BaseClass;
import utility.Log;

/**
 * <p>
 * <b> TODO : Insert description of the class's responsibility/role. </b>
 * </p>
 */
public class TestngTest {

    WebDriver driver;
    protected static String className;
    protected int iRowCount;
    protected int iTestCaseRow;
    String bExecute;
    String sUsername, sPassword, sBrowserName, smodelName, sTestDataPath;


    @BeforeMethod
    public void beforeMethod() throws Exception {

        DOMConfigurator.configure("log4j.xml");
        Log.startTestCase(BaseClass.classname);
        System.out.println("Opening Excel Sheet");
    }


    @AfterMethod
    public void afterMethod() throws InterruptedException {
        // Thread.sleep(2000);
        Log.endTestCaseName(BaseClass.classname);
        System.out.println("Closing Application...");
        System.out.println("***********************************************");
        System.out.println("***********************************************");

        this.driver.close();
        this.driver.quit();

    }


}
