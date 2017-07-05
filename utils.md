public class Utils {

    public static WebDriver driver = null;

    /**
	 * <p>
	 * <b> This Method provides the code for opening a Browser.</b>
	 * @param  BrowswerName as Strings.
	 * @return WebDriver object
	 * </p>
	 */
    public static WebDriver OpenBrowser(final String sBrowserName) throws Exception {
        try {
            System.out.println(sBrowserName);
            if (sBrowserName.equals("IE")) {
                System.out.println("I am in open broeser method");
                DesiredCapabilities capabilities = DesiredCapabilities.internetExplorer();
                capabilities.setCapability(InternetExplorerDriver.INTRODUCE_FLAKINESS_BY_IGNORING_SECURITY_DOMAINS, true);
                DesiredCapabilities.internetExplorer().setCapability("ignoreProtectedModeSettings", true);
                capabilities.setCapability(CapabilityType.ACCEPT_SSL_CERTS, true);
                System.out.println("Clearing Cache and Cookies");
                capabilities.setCapability(InternetExplorerDriver.ENABLE_ELEMENT_CACHE_CLEANUP, true);
                capabilities.setCapability(InternetExplorerDriver.IE_ENSURE_CLEAN_SESSION, true);
                System.out.println("Cleared Cache and Cookies");
                capabilities.setJavascriptEnabled(true);

                System.setProperty("webdriver.ie.driver", OR.propertyFile(OR.ElementProp_File).getProperty("IE"));
                Utils.driver = new InternetExplorerDriver(capabilities);
                System.out.println("IE Browser invoked");
                Utils.driver.manage().deleteAllCookies();
                Utils.driver.manage().window().maximize();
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
                Utils.driver.manage().window().maximize();
                Utils.driver.manage().deleteAllCookies();
            } else if (sBrowserName.equals("Chrome")) {
                Log.info("New Chrome Driver Intiated");
                System.out.println("Browser is not IE");
                System.out.println("Opening Chrome...");
                System.setProperty("webdriver.chrome.driver", OR.propertyFile(OR.ElementProp_File).getProperty("Chrome"));
                Utils.driver = new ChromeDriver();
                Utils.driver.manage().window().maximize();
                Utils.driver.manage().deleteAllCookies();
                // Utils.driver.get(OR.ParentURL);
                System.out.println("Application Launched");
            } else if (sBrowserName.equals("HtmlUnit")) {
                Log.info("New Chrome Driver Intiated");
                System.out.println("Browser is not IE");
                System.out.println("Opening HtmlUnit...");
                HtmlUnitDriver unitdriver = new HtmlUnitDriver();
                unitdriver.setJavascriptEnabled(true);
                // Utils.driver.manage().deleteAllCookies();
                // Utils.driver.get(OR.ParentURL);
                System.out.println("Application Launched");
            }

            // Utils.parentWindow(model);
            // Utils.childWindow();

        } catch (Exception e) {
            Log.error("Class Utils | Method OpenBrowser | Exception Des :" + e.getMessage());
            HtmlReporter.eLog("Class Utils | Method OpenBrowser | Exception", Utils.getMethodName(), e.getMessage().trim(), "FAILED");
            System.out.println("Browser is not IE" + e.getMessage());
            e.printStackTrace();
        }
        return Utils.driver;
    }

    /**
	 * <p>
	 * <b> This Method provides the code for navigating to portal.</b>
	 * @param  URL as Strings.
	 * </p>
	 */
    public static void navigatePage(final String URL) throws Exception {
        try {
            Utils.driver.get(URL);
            System.out.println("Application Launched");
            Thread.sleep(3000);
            
            // Common_Functions.verifyTitle(OR.propertyFile(OR.Property_File).getProperty("title"));

        } catch (Exception e) {
            Log.error("Class Utils | Method getUrl | Exception Des:" + e.getMessage());
            HtmlReporter.eLog("Class Utils | Method navigatePage | Exception", Utils.getMethodName(), e.getMessage().trim(), "FAILED");
            e.printStackTrace();
        }

    }
    
    /**
	 * <p>
	 * <b> This Method provides the code for navigating to portal.</b>
	 * @param  Environment as Strings.
	 * </p>
	 */
    @SuppressWarnings("unused")
	public static void gotoPage(final String env) throws Exception {
        try {
            
            switch (env) {
            case "dev":
            	Utils.driver.get(OR.propertyFile(OR.ElementProp_File).getProperty("URL"));
                System.out.println("Application Launched");
                Thread.sleep(3000);
                break;
            case "qa":
            	driver.get(OR.propertyFile(OR.ElementProp_File).getProperty("URL_QA"));
        		driver.navigate().to("javascript:document.getElementById('overridelink').click()");
        		WebDriverWait wait = new WebDriverWait(driver, 10);
        		   Alert alert = wait.until(ExpectedConditions.alertIsPresent());
        		String page= driver.switchTo().alert().getText();
        		System.out.println(page);
                driver.switchTo().alert().accept();
                break;
           
            }

            // Common_Functions.verifyTitle(OR.propertyFile(OR.Property_File).getProperty("title"));

        } catch (Exception e) {
            Log.error("Class Utils | Method getUrl | Exception Des:" + e.getMessage());
            HtmlReporter.eLog("Class Utils | Method navigatePage | Exception", Utils.getMethodName(), e.getMessage().trim(), "FAILED");
            e.printStackTrace();
        }

    }

    public static void CarmPage(final String model) throws Exception {
        try {
            // Utils.driver.get(OR.ParentURL);
            Utils.parentWindow();
            Utils.childWindow();
        } catch (Exception e) {
            Log.error("Class Utils | Method CarmPage | Exception Des:" + e.getMessage());
            HtmlReporter.eLog("Class Utils | Method CarmPage | Exception", Utils.getMethodName(), e.getMessage().trim(), "FAILED");
            e.printStackTrace();
        }

    }

    /**
	 * <p>
	 * <b> This Method provides the code for getting current TestCase name.</b>
	 * @param  element,data as Strings.
	 * @return TestcaseName
	 * </p>
	 */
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
            HtmlReporter.eLog("Class Utils | Method getTestCaseName | Exception", Utils.getMethodName(), e.getMessage().trim(), "FAILED");
            e.printStackTrace();
        }
        return value;
    }

    /**
	 * <p>
	 * <b> This Method provides the code for providing Implicit Time.</b>
	 * @param  time as int.
	 * </p>
	 */
    public static void implicitWait(final int seconds) throws Exception {
        try {

            Utils.driver.manage().timeouts().implicitlyWait(seconds, TimeUnit.SECONDS);
        } catch (Exception e) {
            Log.error("Class Utils | Method implicitWait | Exception Des:" + e.getMessage());
            HtmlReporter.eLog("Class Utils | Method implicitWait | Exception", Utils.getMethodName(), e.getMessage().trim(), "FAILED");
            e.printStackTrace();
        }
    }

    /**
	 * <p>
	 * <b> This Method provides the code for getting the current window.</b>
	 * </p>
	 */
    public static void parentWindow() throws Exception {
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
            HtmlReporter.eLog("Class Utils | Method parentWindow | Exception", Utils.getMethodName(), e.getMessage().trim(), "FAILED");
        }
    }

    /**
	 * <p>
	 * <b> This Method provides the code for for getting the child windows.</b>
	 * </p>
	 */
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
            HtmlReporter.eLog("Class Utils | Method childWindow | Exception", Utils.getMethodName(), e.getMessage().trim(), "FAILED");
        }
    }

    /**
	 * <p>
	 * <b> This Method provides the code for taking screenshot.</b>
	 * @param  driver object.
	 * </p>
	 */
    public static void takeScreenshot(final WebDriver driver, final String sTestCaseName) throws Exception {
        try {
            File scrFile = ((TakesScreenshot) driver).getScreenshotAs(OutputType.FILE);
            FileUtils.copyFile(scrFile, new File(OR.Path_ScreenShot + sTestCaseName + ".jpg"));
        } catch (Exception e) {
            Log.error("Class Utils | Method takeScreenshot | Exception Des:" + e.getMessage());
            HtmlReporter.eLog("Class Utils | Method takeScreenshot | Exception", Utils.getMethodName(), e.getMessage().trim(), "FAILED");
            throw new Exception();
        }
    }

    /**
	 * <p>
	 * <b> This Method provides the code for taking screenshot.</b>
	 * @param  Name as Strings.
	 * </p>
	 */
    public static void takeScreenshot(final String name) throws Exception {
        try {
            File scrFile = ((TakesScreenshot) Utils.driver).getScreenshotAs(OutputType.FILE);
            FileUtils.copyFile(scrFile, new File(OR.Path_ScreenShot + name + ".jpg"));
        } catch (Exception e) {
            Log.error("Class Utils | Method takeScreenshot | Exception Des:" + e.getMessage());
            HtmlReporter.eLog("Class Utils | Method takeScreenshot | Exception", Utils.getMethodName(), e.getMessage().trim(), "FAILED");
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
            HtmlReporter.eLog("Class Utils | Method childWindow1 | Exception", Utils.getMethodName(), e.getMessage().trim(), "FAILED");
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
            HtmlReporter.eLog("Class Utils | Method childWindow2 | Exception", Utils.getMethodName(), e.getMessage().trim(), "FAILED");
        }
    }

    /**
	 * <p>
	 * <b> This Method provides the code for performing Webdriver Waits.</b>
	 * @param  locator,waitCondition as Strings.
	 * @param time as int
	 * </p>
	 */
    public static void WebdriverWait(final int seconds, final String locator, final String waitCondition) throws Exception {
        try {

            WebDriverWait waitForDrpDown = new WebDriverWait(BaseClass.driver, seconds);
            // waitForDrpDown.until(ExpectedConditions.visibilityOfElementLocated(OR.getLocator(locator)));

            // waitForDrpDown.until(ExpectedConditions.presenceOfElementLocated(OR.getLocator(locator)));
            
            switch (waitCondition) {
            case "visible":
                waitForDrpDown.until(ExpectedConditions.visibilityOfElementLocated(OR.getLocator(locator)));
                break;
            case "presence":
                waitForDrpDown.until(ExpectedConditions.presenceOfElementLocated(OR.getLocator(locator)));
                break;
            case "located":
                waitForDrpDown.until(ExpectedConditions.visibilityOfElementLocated(OR.getLocator(locator)));
                break;
            case "frame":
                waitForDrpDown.until(ExpectedConditions.frameToBeAvailableAndSwitchToIt(locator));
                break;
                     
            }


        } catch (Exception e) {
            Log.error("Class Utils | Method WebdriverWait | Exception Des:" + e.getMessage());
            HtmlReporter.eLog("Class Utils | Method WebdriverWait | Exception", Utils.getMethodName(), e.getMessage().trim(), "FAILED");
            e.printStackTrace();
        }
    }
    
    /**
	 * <p>
	 * <b> This Method provides the code for getting List of elements as Array collection .</b>
	 * @param  Locator,Object,Data as Strings.
	 * </p>
	 */
    public static void List(final String locator, final String object, final String data) throws Exception {
        try {

            List<WebElement> drpListItems = Utils.driver.findElements(locatorValue(locator, object));
            // List<WebElement> drpListItems =
            // BaseClass.driver.findElements(By.className(object));
            System.out.println("dropdown items" + drpListItems);
            for (WebElement temp : drpListItems) {
                System.out.println(temp.getText());
                if (temp.getText().trim().contains(String.valueOf(data))) {
                    temp.click();
                    break;
                }
            }
        } catch (Exception e) {
            Log.error("Class Utils | Method List | Exception Des:" + e.getMessage());
            HtmlReporter.eLog("Class Utils | Method List | Exception", Utils.getMethodName(), e.getMessage().trim(), "FAILED");
            e.printStackTrace();
        }
    }
    
    public static void List(final String locator,final String data) throws Exception {
        try {

            List<WebElement> drpListItems = Utils.driver.findElements(OR.getLocator(locator));
            // List<WebElement> drpListItems =
            // BaseClass.driver.findElements(By.className(object));
            System.out.println("dropdown items" + drpListItems);
            for (WebElement temp : drpListItems) {
                System.out.println(temp.getText());
                if (temp.getText().trim().contains(String.valueOf(data))) {
                    temp.click();
                    break;
                }
            }
        } catch (Exception e) {
            Log.error("Class Utils | Method List | Exception Des:" + e.getMessage());
            HtmlReporter.eLog("Class Utils | Method List | Exception", Utils.getMethodName(), e.getMessage().trim(), "FAILED");
            e.printStackTrace();
        }
    }

    /**
	 * <p>
	 * <b> This Method provides the code for getting List of elements as Array collection .</b>
	 * @param  Locator,Object as Strings.
	 * @param data as int.
	 * </p>
	 */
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
            HtmlReporter.eLog("Class Utils | Method List | Exception", Utils.getMethodName(), e.getMessage().trim(), "FAILED");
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
            HtmlReporter.eLog("Class Utils | Method Messages | Exception", Utils.getMethodName(), e.getMessage().trim(), "FAILED");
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
            HtmlReporter.eLog("Class Utils | Method Messages | Exception", Utils.getMethodName(), e.getMessage().trim(), "FAILED");
            e.printStackTrace();
        }
    }

    public static void Calender(final int year, final String month, final int date, final String locator) throws Exception {
        try {

            Common_Functions.click("calender");
            // BaseClass.driver.findElement(By.className("dijitCalendarYearLabel")).click();
            int i = 2016;
            if (i > year) {
                Utils.List(locator, "object", year);
            } else if (i < year) {
                Utils.List(locator, "object ", year);
            } else if (i == year) {
                Utils.List(locator, "object", year);
            }
            Common_Functions.click("object");
            // BaseClass.driver.findElement(By.className("object")).click();
            Utils.List(locator, "object", month);
            Utils.List(locator, "object", date);
        } catch (Exception e) {
            Log.error("Class Utils | Method Calender | Exception Des:" + e.getMessage());
            HtmlReporter.eLog("Class Utils | Method Calender | Exception", Utils.getMethodName(), e.getMessage().trim(), "FAILED");
            e.printStackTrace();
        }
    }

    /**
	 * <p>
	 * <b> This Method provides the code for Validation .</b>
	 * @param  Expected,locator as Strings.
	 * </p>
	 */
    public static void Assert(final String expected, final String message, final String locator, final String step)
        throws Exception {

        String actual = BaseClass.driver.findElement(OR.getLocator(locator)).getText();
        // String actual =
        // BaseClass.driver.findElement(By.xpath(object)).getText();
        System.out.println("The popup message is : " + actual);
        try {
            Assert.assertEquals(actual, expected, message);
            Utils.Messages(expected, "");
            HtmlReporter.eLog(step, expected, actual, "PASSED");

        } catch (AssertionError e) {
            HtmlReporter.eLog(step + "Class Utils | Method Assert | Exception Des:" + e.getMessage().trim(), expected, actual, "FAILED");
            Log.error("Class Utils | Method Assert | Exception Des:" + e.getMessage());
            e.printStackTrace();
        }
    }

    /**
	 * <p>
	 * <b> This Method provides the code for getting current Method name.</b>
	 * @return MethodName
	 * </p>
	 */
    public static String methodName() throws Exception {
        try {

            String methodName = Thread.currentThread().getStackTrace()[1].getMethodName();
            System.out.println("methodName = " + methodName);
            return methodName;
        } catch (Exception e) {
            HtmlReporter.eLog("Class Utils | Method methodName | Exception", Utils.getMethodName(), e.getMessage().trim(), "FAILED");
            throw (e);
        }
    }

    /**
	 * <p>
	 * <b> This Method provides the code for getting System User name.</b>
	 * @return username
	 * </p>
	 */
    public static String SysUsername() throws Exception {
        try {

            String username = System.getProperty("user.name");
            System.out.println("System Username is :" + username);
            return username;
        } catch (Exception e) {
            Log.error("Class Utils | Method SysUsername | Exception Des:" + e.getMessage());
            HtmlReporter.eLog("Class Utils | Method SysUsername | Exception", Utils.getMethodName(), e.getMessage().trim(), "FAILED");
            throw (e);
        }
    }

    /**
	 * <p>
	 * <b> This Method provides the code for getting system date.</b>
	 * @param  format as Strings.
	 * @return date
	 * </p>
	 */
    public static String SysDate(final String format) throws Exception {
        try {
            // DateFormat df = new SimpleDateFormat("yyyyMMddhhmmss");
            DateFormat df = new SimpleDateFormat(format);
            String SysDate = df.format(new Date());
            System.out.println("System Date is : " + SysDate);
            return SysDate;
        } catch (Exception e) {
            Log.error("Class Utils | Method SysDate | Exception Des:" + e.getMessage());
            HtmlReporter.eLog("Class Utils | Method SysDate | Exception", Utils.getMethodName(), e.getMessage().trim(), "FAILED");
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

    /**
	 * <p>
	 * <b> This Method provides the code for getting current Browser name.</b>
	 * @return Browser
	 * </p>
	 */
    public static String getBrowserName() {
        try {

            Capabilities cap = ((RemoteWebDriver) Utils.driver).getCapabilities();
            String browserName = cap.getBrowserName().toUpperCase();// .toLowerCase();
            System.out.println(browserName);
            return browserName;
        } catch (Exception e) {
            Log.error("Class Utils | Method getBrowserName | Exception Des:" + e.getMessage().trim());
            throw (e);
        }
    }

    /**
   	 * <p>
   	 * <b> This Method provides the code for getting current OS name.</b>
   	 * @return OSName
   	 * </p>
   	 */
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
            Log.error("Class Utils | Method getBrowserName | Exception Des:" + e.getMessage().trim());
            throw (e);
        }
    }

    /**
   	 * <p>
   	 * <b> This Method provides the code for getting current Class name.</b>
   	 * @return ClassName
   	 * </p>
   	 */
    public static String getClassName() throws Exception {
        try {
            String className = Thread.currentThread().getStackTrace()[2].getClassName();
            int lastIndex = className.lastIndexOf('.');
            return className.substring(lastIndex + 1);
        } catch (Exception e) {
            HtmlReporter.eLog("Class Utils | Method getClassName | Exception", Utils.getMethodName(), e.getMessage().trim(), "FAILED");
            throw (e);
        }
    }

    public static String getMethodName() throws Exception {
        try {
            String methodName = Thread.currentThread().getStackTrace()[2].getMethodName();
            int lastIndex = methodName.lastIndexOf('.');
            return methodName.substring(lastIndex + 1);
        } catch (Exception e) {
            HtmlReporter.eLog("Class Utils | Method getMethodName | Exception", Utils.getMethodName(), e.getMessage().trim(), "FAILED");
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

    /**
   	 * <p>
   	 * <b> This Method provides the code for getting Customer name.</b>
   	 * @return CustomerName
   	 * </p>
   	 */
    public static String getCustomerName(final int iTestCaseRow) throws Exception {
        try {
            String cmpnyName = "Sel" + Utils.SysUsername() + Utils.SysDate("yyyyMMddhhmmss");
            System.out.println("Company Name is : " + cmpnyName);
            ExcelUtils.setCellData("Customer", "Company_Name", iTestCaseRow, cmpnyName);
            HtmlReporter.eLog("Customer Name is", cmpnyName, cmpnyName, "INFO");
            return cmpnyName;
        } catch (Exception e) {
            throw (e);
        }
    }


    /**
   	 * <p>
   	 * <b> This Method provides the code for encoding Password.</b>
   	 * @return EncodedPassword
   	 * </p>
   	 */
    public static String encPassword(final String pwd) throws Exception {

        byte[] bytesEncoded = Base64.encodeBase64(pwd.getBytes());
        String encodedpwd = new String(bytesEncoded);
        System.out.println("ecncoded value is " + encodedpwd);
        return encodedpwd;
    }

    /**
   	 * <p>
   	 * <b> This Method provides the code for decoding Password.</b>
   	 * @return DecodedPassword
   	 * </p>
   	 */
    public static String decPassword(final String pwd) throws Exception {

        byte[] valueDecoded = Base64.decodeBase64(pwd);
        String decodedpwd = new String(valueDecoded);
        System.out.println("Decoded value is " + decodedpwd);
        return decodedpwd;
    }

    public static String password(final int row) throws Exception {
        Utils.implicitWait(30);
        String UsrInput = JOptionPane.showInputDialog("Enter Password");
        ExcelUtils.setCellData("Sheet1", "Password", row, UsrInput);
        // driver.switchTo().defaultContent();
        // Utils.childWindow();
        return UsrInput;
    }

    public static void testImageComparison() throws IOException, InterruptedException {
        File screenshot = ((TakesScreenshot) Utils.driver).getScreenshotAs(OutputType.FILE);
        Thread.sleep(3000);
        FileUtils.copyFile(screenshot, new File(OR.Path_ScreenShot + "Image2.jpg"));

        File fileInput = new File(OR.Path_ScreenShot + "Image1.jpg");
        File fileOutPut = new File(OR.Path_ScreenShot + "Image2.jpg");

        BufferedImage bufferfileInput = ImageIO.read(fileInput);
        DataBuffer datafileInput = bufferfileInput.getData().getDataBuffer();
        int sizefileInput = datafileInput.getSize();
        BufferedImage bufferfileOutPut = ImageIO.read(fileOutPut);
        DataBuffer datafileOutPut = bufferfileOutPut.getData().getDataBuffer();
        int sizefileOutPut = datafileOutPut.getSize();
        Boolean matchFlag = true;
        if (sizefileInput == sizefileOutPut) {
            for (int i = 0; i < sizefileInput; i++) {
                if (datafileInput.getElem(i) != datafileOutPut.getElem(i)) {
                    matchFlag = false;
                    break;
                }
            }
            System.out.println("Images are same");
        } else {
            matchFlag = false;
            Assert.assertTrue(matchFlag, "Images are not same");
        }
    }


    public static void CheckImage() throws Exception {

        Utils.WebdriverWait(60, "loginpageImage", "visible");
        WebElement ImageFile = Utils.driver.findElement(OR.getLocator("loginpageImage"));

        Boolean ImagePresent = (Boolean) ((JavascriptExecutor) Utils.driver).executeScript(
            "return arguments[0].complete && typeof arguments[0].naturalWidth != \"undefined\" && arguments[0].naturalWidth > 0",
            ImageFile);
        if (!ImagePresent) {
            System.out.println("Image not displayed.");
        } else {
            System.out.println("Image displayed.");
        }
    }


}