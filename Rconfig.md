public class Config {
    public static void main(final String[] args) {}


    public static String parentFolderLoc = "reports\\";
    		//"\\"+"\\"+"drv3020.in.hsbc\\CARM\\CARM For Corporates\\Testing Updates\\CARM 5.0 - E2E\\Selenium Automation\\Reports\\reports\\";
    

    public static String InputFilePath = "testData\\";
    public static String FilePath = Config.InputFilePath;

    public static String OutputFilePath = Config.parentFolderLoc + "output\\HTML-Automation Results\\";

    // What's the application URL?
    public static String baseUrl = "home.global.hsbc/";
    public static String Username = "";
    public static String Password = "";

    // With what name you wan't to dump results in? e.g.01-03-2014
    public static String Last_Run_Date = "03-11-2016";
    public static String vScreenShotpath = Config.OutputFilePath + "UIScreens_" + ReportHeader.getDate() + "\\";
    public static String vScreenShotLink ="file:///C:/sandbox/workspace/E2E/reports/output/HTML-Automation%20Results/UIScreens_" + ReportHeader.getDate() + "/";
    		//"file:///"+"//"+"drv3020.in.hsbc/CARM/CARM For Corporates/Testing Updates/CARM 5.0 - E2E/Selenium Automation/Reports/reports/output/HTML-Automation%20Results/UIScreens_" + ReportHeader.getDate() + "/";
     

    // What's the default object synchronization time
    public static int DefaultSyncTime = 10;


}