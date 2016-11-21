/*
 * COPYRIGHT. HSBC HOLDINGS PLC 2016. ALL RIGHTS RESERVED.
 *
 * This software is only to be used for the purpose for which it has been
 * provided. No part of it is to be reproduced, disassembled, transmitted,
 * stored in a retrieval system nor translated in any human or computer
 * language in any way or for any other purposes whatsoever without the prior
 * written consent of HSBC Holdings plc.
 */
package Reports;

/**
 * <p>
 * <b> TODO : Insert description of the class's responsibility/role. </b>
 * </p>
 */


import java.io.File;
import java.io.IOException;
import java.text.SimpleDateFormat;
import java.util.Date;
import java.util.TimeZone;

import javax.swing.JOptionPane;

import org.apache.commons.io.FileUtils;
import org.openqa.selenium.OutputType;
import org.openqa.selenium.TakesScreenshot;

import utility.Log;
import utility.Utils;

public class ReportHeader {
    static String testcase, methodName;

    public static void main(final String[] args) {}

    public static void StartUp() throws Exception {
        System.out.println("==================================================================================");
        System.out.println("Selenium -A cross browser test automation framework");
        System.out.println("Point of Contact: Carm Testing Team [Mahesh Kumar]");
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

    public static void CreateFolder(final String vFolderName) {
        File file = new File(String.valueOf(Config.OutputFilePath) + vFolderName + "_" + getDate());
        if (!file.exists() && !file.mkdir()) {
            System.out.println("Failed to create directory! [ " + Config.OutputFilePath + vFolderName + "-" + getDate() + "]");
        }
    }

    public static String getDate() {
        String timeZone = "IST";
        Date date = new Date();
        SimpleDateFormat format = new SimpleDateFormat("dd-MM-yyyy");
        format.setTimeZone(TimeZone.getTimeZone(timeZone));
        return format.format(date);
    }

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
