/*
 * COPYRIGHT. HSBC HOLDINGS PLC 2016. ALL RIGHTS RESERVED.
 *
 * This software is only to be used for the purpose for which it has been
 * provided. No part of it is to be reproduced, disassembled, transmitted,
 * stored in a retrieval system nor translated in any human or computer
 * language in any way or for any other purposes whatsoever without the prior
 * written consent of HSBC Holdings plc.
 */

/**
 * ''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
 *
 * @Script Name : FailedTestCasses
 * @Script Description : This Class provides code for failed Test Scripts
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
package testCases;

/**
 * <p>
 * <b> This Class provides code for failed Test Scripts. </b>
 * </p>
 */


import org.testng.IRetryAnalyzer;
import org.testng.ITestResult;

// implement IRetryAnalyzer interface

/**
 * <p>
 * <b> This Class provide the code related implement IRetryAnalyzer interface for retry Test at Failures.</b>
 * </p>
 */
public class FailedTestCasses implements IRetryAnalyzer {

    int minretryCount = 0;
    int maxretryCount = 2;

    /**
	 * <p>
	 * <b> This Method provides the code related to retry functionality at the time of test Failures.</b>
     * @param Result parameter as ITestResult 
	 * </p>
	 */
    public boolean retry(final ITestResult result) {

        if (this.minretryCount <= this.maxretryCount) {

            System.out.println("Following test is failing====" + result.getName());
            System.out.println("Retrying the test Count is=== " + (this.minretryCount + 1));
            this.minretryCount++;
            return true;
        }
        return false;
    }

}

