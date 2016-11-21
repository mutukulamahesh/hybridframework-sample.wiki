package utility;

import java.io.File;
import java.text.DateFormat;
import java.text.SimpleDateFormat;
import java.util.Date;
import java.util.List;
import java.util.Set;
import java.util.TimeZone;
import java.util.concurrent.TimeUnit;

import org.apache.commons.io.FileUtils;
import org.openqa.selenium.By;
import org.openqa.selenium.Capabilities;
import org.openqa.selenium.OutputType;
import org.openqa.selenium.TakesScreenshot;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.firefox.FirefoxDriver;
import org.openqa.selenium.ie.InternetExplorerDriver;
import org.openqa.selenium.remote.CapabilityType;
import org.openqa.selenium.remote.DesiredCapabilities;
import org.openqa.selenium.remote.RemoteWebDriver;
import org.openqa.selenium.support.ui.ExpectedConditions;
import org.openqa.selenium.support.ui.WebDriverWait;
import org.testng.Assert;
import org.testng.Reporter;

import ApplicationModules.BaseClass;
import ObjectRepositories.OR;
import Reports.HtmlReporter;

/**
 * <p>
 * <b> TODO : Insert description of the class's responsibility/role. </b>
 * </p>
 */
public class Utils {

    public static WebDriver driver = null;

    public static WebDriver OpenBrowser(final String sBrowserName) throws Exception {
        try {
            System.out.println(sBrowserName);
            if (sBrowserName.equals("IE")) {
                System.out.println("I am in open broeser method");
                DesiredCapabilities capabilities = DesiredCapabilities.internetExplorer();
                capabilities.setCapability(InternetExplorerDriver.INTRODUCE_FLAKINESS_BY_IGNORING_SECURITY_DOMAINS, true);
                DesiredCapabilities.internetExplorer().setCapability("ignoreProtectedModeSettings", true);
                capabilities.setCapability(CapabilityType.ACCEPT_SSL_CERTS, true);
                capabilities.setJavascriptEnabled(true);

                System.setProperty("webdriver.ie.driver", OR.IE);
                Utils.driver = new InternetExplorerDriver(capabilities);
                System.out.println("IE Browser invoked");
                Utils.driver.manage().deleteAllCookies();
                Log.info("New IE Driver Intiated");
                Utils.driver.manage().timeouts().implicitlyWait(10, TimeUnit.SECONDS);
                // Utils.driver.get(OR.ParentURL);
                Log.info("Application Launched");
                System.out.println("Application Launched");

            } else if (sBrowserName.equals("Mozila")) {
                Log.info("New FireFox Driver Intiated");
                System.out.println("Browser is not IE");
                System.out.println("Opening Mozila...");
                Utils.driver = new FirefoxDriver();
                // Utils.driver.get(OR.ParentURL);

            } else if (sBrowserName.equals("Chrome")) {
                Log.info("New Chrome Driver Intiated");
                System.out.println("Browser is not IE");
                System.out.println("Opening Chrome...");

                System.setProperty("webdriver.chrome.driver", OR.Chrome);
                Utils.driver = new ChromeDriver();
                // Utils.driver.get(OR.ParentURL);
                System.out.println("Application Launched");
            }

            // Utils.parentWindow(model);
            // Utils.childWindow();

        } catch (Exception e) {
            Log.error("Class Utils | Method OpenBrowser | Exception Des :" + e.getMessage());
            HtmlReporter.eLog("Class Utils | Method OpenBrowser | Exception", Utils.getMethodName(), e.getMessage(), "FAILED");
            System.out.println("Browser is not IE" + e.getMessage());
            e.printStackTrace();
        }
        return Utils.driver;
    }

    public static void navigatePage(final String url) throws Exception {
        try {
            Utils.driver.get(url);

        } catch (Exception e) {
            Log.error("Class Utils | Method getUrl | Exception Des:" + e.getMessage());
            HtmlReporter.eLog("Class Utils | Method navigatePage | Exception", Utils.getMethodName(), e.getMessage(), "FAILED");
            e.printStackTrace();
        }

    }

    public static void CarmPage(final String model) throws Exception {
        try {
            // Utils.driver.get(OR.ParentURL);
            Utils.parentWindow(model);
            Utils.childWindow();
        } catch (Exception e) {
            Log.error("Class Utils | Method CarmPage | Exception Des:" + e.getMessage());
            HtmlReporter.eLog("Class Utils | Method CarmPage | Exception", Utils.getMethodName(), e.getMessage(), "FAILED");
            e.printStackTrace();
        }

    }

    public static String getTestCaseName(final String sTestCase) throws Exception {
        String value = sTestCase;
        try {
            int posi = value.indexOf("@");
            value = value.substring(0, posi);
            posi = value.lastIndexOf(".");
            value = value.substring(posi + 1);
            return value;
        } catch (Exception e) {
            Log.error("Class Utils | Method getTestCaseName | Exception Des:" + e.getMessage());
            HtmlReporter.eLog("Class Utils | Method getTestCaseName | Exception", Utils.getMethodName(), e.getMessage(), "FAILED");
            e.printStackTrace();
        }
        return value;
    }

    public static void implicitWait(final int seconds) throws Exception {
        try {

            Utils.driver.manage().timeouts().implicitlyWait(seconds, TimeUnit.SECONDS);
        } catch (Exception e) {
            Log.error("Class Utils | Method implicitWait | Exception Des:" + e.getMessage());
            HtmlReporter.eLog("Class Utils | Method implicitWait | Exception", Utils.getMethodName(), e.getMessage(), "FAILED");
            e.printStackTrace();
        }
    }

    public static void parentWindow(final String model) throws Exception {
        try {
            Utils.driver.manage().window().maximize();
            System.out.println("Site launched");
            String title = Utils.driver.getTitle();
            System.out.println("***********************************************************************************");
            System.out.println("***********************************************************************************");
            System.out.println("Main Window :" + title);
            /*
             * if (model.equals("HUB")) {
             * Utils.driver.findElement(locatorValue(OR.xpath,
             * OR.HubQa44)).click(); // WebElement element = //
             * Utils.driver.findElement(locatorValue(OR.xpath, // OR.HubQa44));
             * // WebElement element = //
             * Utils.driver.findElement(By.xpath(OR.HubQa44)); //
             * element.click(); System.out.println("Model is Hub"); Log.info(
             * "Model is Hub"); } else if (model.equals("HUBS")) {
             * Utils.driver.findElement(locatorValue(OR.xpath,
             * OR.HubsQa44)).click(); // WebElement element = //
             * Utils.driver.findElement(By.xpath(OR.HubsQa44)); //
             * element.click(); System.out.println("Model is HUBS"); Log.info(
             * "Model is HUBS"); } else if (model.equals("HBAP")) {
             * Utils.driver.findElement(locatorValue(OR.xpath,
             * OR.HbapQa44)).click(); // WebElement element = //
             * Utils.driver.findElement(By.xpath(OR.HbapQa44)); //
             * element.click(); System.out.println("Model is HBAP"); Log.info(
             * "Model is HBAP"); } else if (model.equals("HBEU")) {
             * Utils.driver.findElement(locatorValue(OR.xpath,
             * OR.HbeuQa44)).click(); // WebElement element = //
             * Utils.driver.findElement(By.xpath(OR.HbeuQa44)); //
             * element.click(); System.out.println("Model is HBEU"); Log.info(
             * "Model is HBEU"); }
             */

        } catch (Exception e) {
            // throw (e);
            e.printStackTrace();
            Log.error("Class Utils | Method parentWindow | Exception Des:" + e.getMessage());
            HtmlReporter.eLog("Class Utils | Method parentWindow | Exception", Utils.getMethodName(), e.getMessage(), "FAILED");
        }
    }

    public static void childWindow() throws Exception {

        try {
            @SuppressWarnings("rawtypes")
            Set handles = Utils.driver.getWindowHandles();
            System.out.println("Handles:" + handles);
            String firstWinHandle = Utils.driver.getWindowHandle();
            System.out.println("First Handle:" + firstWinHandle);
            System.out.println("First Handle URL: " + Utils.driver.getCurrentUrl());
            System.out.println("First Handle Title: " + Utils.driver.getTitle());
            System.out.println("***********************************************************************************");
            System.out.println("***********************************************************************************");

            handles.remove(firstWinHandle);
            String winHandle = (String) handles.iterator().next();
            System.out.println("window: " + winHandle);
            if (winHandle != firstWinHandle) {
                String secondWinHandle = winHandle;
                System.out.println("Second window: " + secondWinHandle);
                Utils.driver.switchTo().window(secondWinHandle);
                String title1 = Utils.driver.getTitle();
                System.out.println("Second window Title: " + title1);
                String url = Utils.driver.getCurrentUrl();
                System.out.println("Second Window url: " + url);

                System.out.println("***********************************************************************************");
                System.out.println("***********************************************************************************");
                Utils.driver.switchTo().frame(1);
            }

        } catch (Exception e) {
            e.printStackTrace();
            Log.error("Class Utils | Method childWindow | Exception Des:" + e.getMessage());
            HtmlReporter.eLog("Class Utils | Method childWindow | Exception", Utils.getMethodName(), e.getMessage(), "FAILED");
        }
    }

    public static void takeScreenshot(final WebDriver driver, final String sTestCaseName) throws Exception {
        try {
            File scrFile = ((TakesScreenshot) driver).getScreenshotAs(OutputType.FILE);
            FileUtils.copyFile(scrFile, new File(OR.Path_ScreenShot + sTestCaseName + ".jpg"));
        } catch (Exception e) {
            Log.error("Class Utils | Method takeScreenshot | Exception Des:" + e.getMessage());
            HtmlReporter.eLog("Class Utils | Method takeScreenshot | Exception", Utils.getMethodName(), e.getMessage(), "FAILED");
            throw new Exception();
        }
    }

    public static void takeScreenshot(final String name) throws Exception {
        try {
            File scrFile = ((TakesScreenshot) Utils.driver).getScreenshotAs(OutputType.FILE);
            FileUtils.copyFile(scrFile, new File(OR.Path_ScreenShot + name + ".jpg"));
        } catch (Exception e) {
            Log.error("Class Utils | Method takeScreenshot | Exception Des:" + e.getMessage());
            HtmlReporter.eLog("Class Utils | Method takeScreenshot | Exception", Utils.getMethodName(), e.getMessage(), "FAILED");
            throw new Exception();
        }
    }

    public static void childWindow1() throws Exception {
        try {

            Set<String> AllWindows = BaseClass.driver.getWindowHandles();
            System.out.println("Handles present :" + AllWindows);
            String parentWindow = (String) AllWindows.toArray()[0];
            System.out.println("Parent Window Handle code :" + AllWindows.toArray()[0]);
            System.out.println("Parent: " + parentWindow);
            String childWindow1 = (String) AllWindows.toArray()[1];
            System.out.println("Child Window handle code : " + AllWindows.toArray()[1]);
            System.out.println("Child1: " + childWindow1);
            // String childWindow2 = (String) AllWindows.toArray()[2];
            // System.out.println("Child Window handle code : " +
            // AllWindows.toArray()[2]);
            // System.out.println("Child2: " + childWindow2);

            BaseClass.driver.switchTo().window(childWindow1);
            System.out.println(BaseClass.driver.getTitle());
            BaseClass.driver.switchTo().frame(1);
        } catch (Exception e) {
            e.printStackTrace();
            Log.error("Class Utils | Method childWindow1 | Exception Des:" + e.getMessage());
            HtmlReporter.eLog("Class Utils | Method childWindow1 | Exception", Utils.getMethodName(), e.getMessage(), "FAILED");
        }
    }

    public static void childWindow2() throws Exception {
        try {
            Set<String> AllWindows = BaseClass.driver.getWindowHandles();
            System.out.println("Handles present :" + AllWindows);
            String parentWindow = (String) AllWindows.toArray()[0];
            System.out.println("Parent Window Handle code :" + AllWindows.toArray()[0]);
            System.out.println("Parent: " + parentWindow);
            String childWindow1 = (String) AllWindows.toArray()[1];
            System.out.println("Child Window handle code : " + AllWindows.toArray()[1]);
            System.out.println("Child1: " + childWindow1);
            String childWindow2 = (String) AllWindows.toArray()[2];
            System.out.println("Child Window handle code : " + AllWindows.toArray()[2]);
            System.out.println("Child2: " + childWindow2);

            // Utils.driver.switchTo().window((String)
            // AllWindows.toArray()[2]);

            BaseClass.driver.switchTo().window(childWindow2);
            String title = BaseClass.driver.getTitle();
            System.out.println("Title of the Window: " + title);
            Log.info("In the " + title + " Window");
            BaseClass.driver.switchTo().frame(1);


        } catch (Exception e) {
            e.printStackTrace();
            Log.error("Class Utils | Method childWindow2 | Exception Des:" + e.getMessage());
            HtmlReporter.eLog("Class Utils | Method childWindow2 | Exception", Utils.getMethodName(), e.getMessage(), "FAILED");
        }
    }

    public static void WebdriverWait(final int seconds, final String object, final String locator) throws Exception {
        try {

            WebDriverWait waitForDrpDown = new WebDriverWait(BaseClass.driver, seconds);
            waitForDrpDown.until(ExpectedConditions.visibilityOfElementLocated(locatorValue(locator, object)));
            // waitForDrpDown.until(ExpectedConditions.visibilityOfElementLocated(By.xpath(object)));
        } catch (Exception e) {
            Log.error("Class Utils | Method WebdriverWait | Exception Des:" + e.getMessage());
            HtmlReporter.eLog("Class Utils | Method WebdriverWait | Exception", Utils.getMethodName(), e.getMessage(), "FAILED");
            e.printStackTrace();
        }
    }

    public static void List(final String locator, final String object, final String data) throws Exception {
        try {

            List<WebElement> drpListItems = Utils.driver.findElements(locatorValue(locator, object));
            // List<WebElement> drpListItems =
            // BaseClass.driver.findElements(By.className(object));
            System.out.println("dropdown items" + drpListItems);
            for (WebElement temp : drpListItems) {
                System.out.println(temp.getText());
                if (temp.getText().trim().equals(String.valueOf(data))) {
                    temp.click();
                    break;
                }
            }
        } catch (Exception e) {
            Log.error("Class Utils | Method List | Exception Des:" + e.getMessage());
            HtmlReporter.eLog("Class Utils | Method List | Exception", Utils.getMethodName(), e.getMessage(), "FAILED");
            e.printStackTrace();
        }
    }

    public static void List(final String locator, final String object, final int data) throws Exception {
        try {

            List<WebElement> drpListItems = Utils.driver.findElements(locatorValue(locator, object));
            System.out.println("dropdown items" + drpListItems);
            for (WebElement temp : drpListItems) {
                System.out.println(temp.getText());
                if (temp.getText().trim().equals(String.valueOf(data))) {
                    temp.click();
                    break;
                }
            }
        } catch (Exception e) {
            Log.error("Class Utils | Method List | Exception Des:" + e.getMessage());
            HtmlReporter.eLog("Class Utils | Method List | Exception", Utils.getMethodName(), e.getMessage(), "FAILED");
            e.printStackTrace();
        }
    }

    public static void Messages(final String object, final String data) throws Exception {
        try {

            System.out.println(data + "" + object);
            Log.info(data + "" + object);
            Reporter.log(data + "" + object);
        } catch (Exception e) {
            Log.error("Class Utils | Method Messages | Exception Des:" + e.getMessage());
            HtmlReporter.eLog("Class Utils | Method Messages | Exception", Utils.getMethodName(), e.getMessage(), "FAILED");
            e.printStackTrace();
        }
    }

    public static void Messages(final String object, final int data) throws Exception {
        try {
            System.out.println(data + "" + object);
            Log.info(data + "" + object);
            Reporter.log(data + "" + object);
        } catch (Exception e) {
            Log.error("Class Utils | Method Messages | Exception Des:" + e.getMessage());
            HtmlReporter.eLog("Class Utils | Method Messages | Exception", Utils.getMethodName(), e.getMessage(), "FAILED");
            e.printStackTrace();
        }
    }

    public static void Calender(final int year, final String month, final int date, final String locator) throws Exception {
        try {

            Common_Functions.click(OR.classname, "dijitCalendarYearLabel");
            // BaseClass.driver.findElement(By.className("dijitCalendarYearLabel")).click();
            int i = OR.j;
            if (i > year) {
                Utils.List(locator, "object", year);
            } else if (i < year) {
                Utils.List(locator, "object ", year);
            } else if (i == year) {
                Utils.List(locator, "object", year);
            }
            Common_Functions.click(locator, "object");
            // BaseClass.driver.findElement(By.className("object")).click();
            Utils.List(locator, "object", month);
            Utils.List(locator, "object", date);
        } catch (Exception e) {
            Log.error("Class Utils | Method Calender | Exception Des:" + e.getMessage());
            HtmlReporter.eLog("Class Utils | Method Calender | Exception", Utils.getMethodName(), e.getMessage(), "FAILED");
            e.printStackTrace();
        }
    }

    public static void Assert(final String expected, final String message, final String object, final String locator,
        final String step) throws Exception {

        String actual = BaseClass.driver.findElement(locatorValue(locator, object)).getText();
        // String actual =
        // BaseClass.driver.findElement(By.xpath(object)).getText();
        System.out.println("The popup message is : " + actual);
        try {
            Assert.assertEquals(actual, expected, message);
            Utils.Messages(expected, "");
            HtmlReporter.eLog(step, expected, actual, "PASSED");

        } catch (AssertionError e) {
            HtmlReporter.eLog(step + "Class Utils | Method Assert | Exception Des:" + e.getMessage(), expected, actual, "FAILED");
            Log.error("Class Utils | Method Assert | Exception Des:" + e.getMessage());
            e.printStackTrace();
        }
    }

    public static String methodName() throws Exception {
        try {

            String methodName = Thread.currentThread().getStackTrace()[1].getMethodName();
            System.out.println("methodName = " + methodName);
            return methodName;
        } catch (Exception e) {
            HtmlReporter.eLog("Class Utils | Method methodName | Exception", Utils.getMethodName(), e.getMessage(), "FAILED");
            throw (e);
        }
    }

    public static String SysUsername() throws Exception {
        try {

            String username = System.getProperty("user.name");
            System.out.println("System Username is :" + username);
            return username;
        } catch (Exception e) {
            Log.error("Class Utils | Method SysUsername | Exception Des:" + e.getMessage());
            HtmlReporter.eLog("Class Utils | Method SysUsername | Exception", Utils.getMethodName(), e.getMessage(), "FAILED");
            throw (e);
        }
    }

    public static String SysDate(final String format) throws Exception {
        try {
            // DateFormat df = new SimpleDateFormat("yyyyMMddhhmmss");
            DateFormat df = new SimpleDateFormat(format);
            String SysDate = df.format(new Date());
            System.out.println("System Date is : " + SysDate);
            return SysDate;
        } catch (Exception e) {
            Log.error("Class Utils | Method SysDate | Exception Des:" + e.getMessage());
            HtmlReporter.eLog("Class Utils | Method SysDate | Exception", Utils.getMethodName(), e.getMessage(), "FAILED");
            throw (e);
        }
    }

    public static By locatorValue(final String locatorTpye, final String value) {
        By by;
        switch (locatorTpye) {
        case "id":
            by = By.id(value);
            break;
        case "name":
            by = By.name(value);
            break;
        case "xpath":
            by = By.xpath(value);
            break;
        case "css":
            by = By.cssSelector(value);
            break;
        case "linkText":
            by = By.linkText(value);
            break;
        case "partialLinkText":
            by = By.partialLinkText(value);
            break;
        case "classname":
            by = By.className(value);
            break;
        default:
            by = null;
            break;
        }
        return by;
    }

    public static String getBrowserName() {
        try {

            Capabilities cap = ((RemoteWebDriver) Utils.driver).getCapabilities();
            String browserName = cap.getBrowserName().toUpperCase();// .toLowerCase();
            System.out.println(browserName);
            return browserName;
        } catch (Exception e) {
            Log.error("Class Utils | Method getBrowserName | Exception Des:" + e.getMessage());
            throw (e);
        }
    }

    public static String getOsName() {
        try {

            Capabilities cap = ((RemoteWebDriver) Utils.driver).getCapabilities();
            String os = cap.getPlatform().toString();
            System.out.println(os);
            String v = cap.getVersion().toString();
            System.out.println(v);
            String osv = os + v;
            System.out.println(osv);
            return os;
        } catch (Exception e) {
            Log.error("Class Utils | Method getBrowserName | Exception Des:" + e.getMessage());
            throw (e);
        }
    }

    public static String getClassName() throws Exception {
        try {
            String className = Thread.currentThread().getStackTrace()[2].getClassName();
            int lastIndex = className.lastIndexOf('.');
            return className.substring(lastIndex + 1);
        } catch (Exception e) {
            HtmlReporter.eLog("Class Utils | Method getClassName | Exception", Utils.getMethodName(), e.getMessage(), "FAILED");
            throw (e);
        }
    }

    public static String getMethodName() throws Exception {
        try {
            String methodName = Thread.currentThread().getStackTrace()[2].getMethodName();
            int lastIndex = methodName.lastIndexOf('.');
            return methodName.substring(lastIndex + 1);
        } catch (Exception e) {
            HtmlReporter.eLog("Class Utils | Method getMethodName | Exception", Utils.getMethodName(), e.getMessage(), "FAILED");
            throw (e);
        }
    }

    public static String getDateAsString() {
        SimpleDateFormat sdfdate = new SimpleDateFormat("dd-MM-yyyy hh:mm:ss a");
        String timeZone = "IST";
        Date date = new Date();
        sdfdate.setTimeZone(TimeZone.getTimeZone(timeZone));
        return sdfdate.format(date);
    }


}