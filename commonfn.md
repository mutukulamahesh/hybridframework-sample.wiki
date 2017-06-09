public class Common_Functions extends BaseClass {


    public Common_Functions(final WebDriver driver) throws Exception {
        super(driver);
        // TODO Auto-generated constructor stub
    }

	/**
	 * <p>
	 * <b> This Method provides the code for find the WebElement and returns the same.</b>
	 * @param  locator  as Strings.
	 * @return element.
	 * </p>
	 */  
    public static WebElement element(final String locator) throws IOException, Exception {

        try {
            Utils.implicitWait(30);
           WebElement element= BaseClass.driver.findElement(OR.getLocator(locator));
            return element;

        } catch (Exception e) {
            System.out.println(e.getMessage());
            Log.info("In Click Method : " + e.getMessage());
            HtmlReporter.eLog("Class Common_Functions  | Method element | Exception", Utils.getMethodName(), e.getMessage(),
                "FAILED");
        }
		return null;
    }
    
	/**
	 * <p>
	 * <b> This Method provides the code to find the WebElements and returns the List.</b>
	 * @param  locator  as String.
	 * @return elements List.
	 * </p>
	 */
    public static List<WebElement> elements(final String locator) throws IOException, Exception {

        try {
            Utils.implicitWait(30);
           List <WebElement> element= BaseClass.driver.findElements(OR.getLocator(locator));
            return element;

        } catch (Exception e) {
            System.out.println(e.getMessage());
            Log.info("In Click Method : " + e.getMessage());
            HtmlReporter.eLog("Class Common_Functions  | Method element | Exception", Utils.getMethodName(), e.getMessage(),
                "FAILED");
        }
		return null;
    }
    
	/**
	 * <p>
	 * <b> This Method provides the code for performing Click operation .</b>
	 * @param  element  as Strings.
	 * </p>
	 */
    public static void click(final String element) throws IOException, Exception {

        try {
        	
            Utils.implicitWait(30);
            BaseClass.driver.findElement(OR.getLocator(element)).click();

        } catch (Exception e) {
            System.out.println(e.getMessage());
            Log.info("In Click Method : " + e.getMessage());
            HtmlReporter.eLog("Class Common_Functions  | Method click | Exception", Utils.getMethodName(), e.getMessage(),
                "FAILED");
        }
    }
    
	/**
	 * <p>
	 * <b> This Method provides the code for performing Click operation .</b>
	 * @param  element, msg for validation  as Strings.
	 * @param validate as boolean
	 * </p>
	 */
    public static void click(final String element, String msgForLog,Boolean validate) throws IOException, Exception {

        try {
        	
        	if(validate)
        	{
        		Common_Functions.isDisplayed(element, msgForLog);
        		Common_Functions.isEnabled(element, msgForLog);
        	}
        	
            Utils.implicitWait(30);
            BaseClass.driver.findElement(OR.getLocator(element)).click();

        } catch (Exception e) {
            System.out.println(e.getMessage());
            Log.info("In Click Method : " + e.getMessage());
            HtmlReporter.eLog("Class Common_Functions  | Method click | Exception", Utils.getMethodName(), e.getMessage(),
                "FAILED");
        }
    }
	/**
	 * <p>
	 * <b> This Method provides the code for performing Click operation .</b>
	 * @param  locator,object,methodname  as Strings.
	 * </p>
	 */
    public static void click(final String locator, final String object, final String methodName) throws Exception {

        try {
            Utils.implicitWait(30);
            BaseClass.driver.findElement(Utils.locatorValue(locator, object)).click();
            HtmlReporter.eLog("Verify " + methodName + " Tab", "In " + Utils.getMethodName(), "In " + Utils.getMethodName(),
                "PASSED");
        } catch (Exception e) {
            System.out.println(e.getMessage());
            Log.info("In Click Method : " + e.getMessage());
            HtmlReporter.eLog("Class" + methodName + " | Method click | Exception", Utils.getMethodName(), e.getMessage(),
                "FAILED");
        }
        // return object;
    }

	/**
	 * <p>
	 * <b> This Method provides the code for performing action on Textbox .</b>
	 * @param  element,data  as Strings.
	 * </p>
	 */
    public static void textBox(final String element, final String data) throws Exception {
        Log.info("Searching TextBox");
        try {
            Utils.implicitWait(30);
            BaseClass.driver.findElement(OR.getLocator(element)).sendKeys(String.valueOf(data));
        } catch (Exception e) {
            System.out.println(e.getMessage());
            HtmlReporter.eLog("Class Common_Functions | Method textBox | Exception", Utils.getMethodName(), e.getMessage(),
                "FAILED");
            Log.info("In TextBox Method : " + e.getMessage());
        }
    }

	/**
	 * <p>
	 * <b> This Method provides the code for performing action on Textbox .</b>
	 * @param  element  as Strings.
	 * @param data as int.
	 * </p>
	 */
    public static void textBox(final String element, final int data) throws Exception {
        Log.info("Searching TextBox");
        try {  
            Utils.implicitWait(30);
            BaseClass.driver.findElement(OR.getLocator(element)).sendKeys(String.valueOf(data));
            } catch (Exception e) {
            System.out.println(e.getMessage());
            HtmlReporter.eLog("Class Common_Functions | Method textBox | Exception", Utils.getMethodName(), e.getMessage(),
                "FAILED");
            Log.info("In TextBox Method : " + e.getMessage());
        }
    }

	/**
	 * <p>
	 * <b> This Method provides the code for getting Text from element.</b>
	 * @param  element  as Strings.
	 * @return Text.
	 * </p>
	 */
    public static String getText(final String element) throws IOException, Exception {

       
            Utils.implicitWait(30);
            String text = BaseClass.driver.findElement(OR.getLocator(element)).getText();
            return text;

    }
    
	/**
	 * <p>
	 * <b> This Method provides the code for getting value of an element.</b>
	 * @param  element  as Strings.
	 * @return Value.
	 * </p>
	 */
    public static String getTextValue(final String element) throws IOException, Exception {

        
        Utils.implicitWait(30);
        String text = BaseClass.driver.findElement(OR.getLocator(element)).getAttribute("value");
        return text;

}
    /*
    public static String getValue(final String element) throws IOException, Exception {

        
        Utils.implicitWait(30);
        String value = BaseClass.driver.findElement(OR.getLocator(element)).getAttribute("value");
        return value;

}*/

	/**
	 * <p>
	 * <b> This Method provides the code for selecting tab from Menu.</b>
	 * @param  element  as Strings.
	 * </p>
	 */
    public static void selectTab(final String element, final String methodName) throws IOException, Exception {

        try {
            Utils.implicitWait(30);
            BaseClass.driver.findElement(OR.getLocator(element)).click();
            HtmlReporter.eLog("Verify " + methodName + " Tab", "In " + methodName, "In " + methodName, "PASSED");

        } catch (Exception e) {
            System.out.println(e.getMessage());
            Log.info("In selectTab Method : " + e.getMessage());
            HtmlReporter.eLog("Class Common_Functions | Method selectTab | Exception", Utils.getMethodName(), e.getMessage(),
                "FAILED");
        }
    }

    /*
    public static void Select_RmName(final String locator, final String object) throws IOException, Exception {
        Log.info("Searching Dropdown box");
        try {
            Utils.implicitWait(30);

            WebElement element = BaseClass.driver.findElement(Utils.locatorValue(locator, object));
            // WebElement element =
            // BaseClass.driver.findElement(By.xpath(object));
            Select dropdown = new Select(element);
            Utils.implicitWait(30);
            WebElement option = dropdown.getFirstSelectedOption();
            option.click();

        } catch (Exception e) {
            System.out.println(e.getMessage());
            Log.info("In Select_RmName Method : " + e.getMessage());
            HtmlReporter.eLog("Class Common_Functions | Method Select_RmName | Exception", Utils.getMethodName(), e.getMessage(),
                "FAILED");
        }

    }
*/
    public static void popupWindow() throws IOException, Exception {

        try {
            String parentWindowHandler = BaseClass.driver.getWindowHandle();
            System.out.println(parentWindowHandler);
            String subWindowHandler = null;
            Set<String> handles = BaseClass.driver.getWindowHandles();
            Iterator<String> iterator = handles.iterator();
            while (iterator.hasNext()) {
                subWindowHandler = iterator.next();
            }
            BaseClass.driver.switchTo().window(subWindowHandler);
            System.out.println(subWindowHandler);
            BaseClass.driver.switchTo().frame(1);


        } catch (Exception e) {
            System.out.println(e.getMessage());
            Log.info("In popupWindow Method : " + e.getMessage());
            HtmlReporter.eLog("Class Common_Functions | Method popupWindow | Exception", Utils.getMethodName(), e.getMessage(),
                "FAILED");
        }

    }


  /*  public static void dropDown(final String object, final String data) throws IOException, Exception {
        Log.info("Searching Dropdown box");
        try {
            Utils.implicitWait(30);
            WebElement element = BaseClass.driver.findElement(By.id(object));
            Log.info("Drop Down found for the customer");
            Select dropdown = new Select(element);
            Thread.sleep(1000);
            dropdown.selectByVisibleText(data);
            Log.info("Selected " + data + " in the Drop Down");

            
              List dropdownitems =
              BaseClass.driver.findElements(By.id(object)); Log.info(
              "Drop Down found for the customer"); int dropdownitems_Size =
              dropdownitems.size(); System.out.println(
              "Dropdown item size is:" + dropdownitems_Size); ((WebElement)
              dropdownitems.get(6)).click(); Log.info(
              "Selected Reports in the Drop Down");
             


        } catch (Exception e) {
            System.out.println(e.getMessage());
            Log.info("In Select Method : " + e.getMessage());
            HtmlReporter.eLog("Class Common_Functions | Method dropDown | Exception", Utils.getMethodName(), e.getMessage(),
                "FAILED");
        }

    }
*/
    /*
     * public static void dropDownByText(final String object, final String
     * data) throws IOException, Exception { Log.info("Searching Dropdown box"
     * ); try { Utils.implicitWait(30); WebElement element =
     * BaseClass.driver.findElement(By.xpath(object)); Log.info(
     * "Drop Down found for the customer"); Select dropdown = new
     * Select(element); Thread.sleep(1000); dropdown.selectByVisibleText(data);
     * Log.info("Selected " + data + " in the Drop Down");
     *
     *
     * } catch (Exception e) { System.out.println(e.getMessage()); Log.info(
     * "In Select Method : " + e.getMessage()); HtmlReporter.eLog(
     * "Class Common_Functions | Method dropDownByText | Exception",
     * Utils.getMethodName(), e.getMessage(), "FAILED"); }
     *
     * }
     *
     * public static void dropDownByIndex(final String object, final int data)
     * throws IOException, Exception { Log.info("Searching Dropdown box"); try
     * { Utils.implicitWait(30); WebElement element =
     * BaseClass.driver.findElement(By.xpath(object)); Log.info(
     * "Drop Down found for the customer"); Select dropdown = new
     * Select(element); Thread.sleep(1000); // int foo =
     * Integer.parseInt(data); dropdown.selectByIndex(data); Log.info(
     * "Selected " + data + " in the Drop Down");
     *
     *
     * } catch (Exception e) { System.out.println(e.getMessage()); Log.info(
     * "In Select Method : " + e.getMessage()); HtmlReporter.eLog(
     * "Class Common_Functions | Method dropDownByIndex | Exception",
     * Utils.getMethodName(), e.getMessage(), "FAILED"); }
     *
     * }
     *
     * public static void dropDownByIndex_name(final String object, final int
     * data) throws IOException, Exception { Log.info("Searching Dropdown box"
     * ); try { Utils.implicitWait(30); WebElement element =
     * BaseClass.driver.findElement(By.name(object)); Log.info(
     * "Drop Down found for the customer"); Select dropdown = new
     * Select(element); Thread.sleep(1000); dropdown.selectByIndex(data);
     * Log.info("Selected " + data + " in the Drop Down");
     *
     *
     * } catch (Exception e) { System.out.println(e.getMessage()); Log.info(
     * "In Select Method : " + e.getMessage()); HtmlReporter.eLog(
     * "Class Common_Functions | Method dropDownByIndex_name | Exception",
     * Utils.getMethodName(), e.getMessage(), "FAILED"); }
     *
     * }
     *
     */
	/**
	 * <p>
	 * <b> This Method provides the code for performing action on dropdown.</b>
	 * @param  element,select by,value  as Strings.
	 * </p>
	 */
    public static void selectBy(final String locator, final String selectBy, final String value) throws IOException, Exception {

        try {
            // WebElement element =
            // BaseClass.driver.findElement(Utils.locatorValue(locator,
            // object));
            WebElement element = BaseClass.driver.findElement(OR.getLocator(locator));
            Select select = new Select(element);
            Thread.sleep(50);
            switch (selectBy) {
            case "text":
                select.selectByVisibleText(value);
                break;
            case "index":
                select.selectByIndex(Integer.parseInt(value));
                break;
            case "value":
                select.selectByValue(value);
                break;
            }
            //element.sendKeys(Keys.TAB);
            
        } catch (Exception e) {
            System.out.println(e.getMessage());
            Log.info("In selectBy Method : " + e.getMessage());
            HtmlReporter.eLog("Class Common_Functions | Method selectBy | Exception", Utils.getMethodName(), e.getMessage(),
                "FAILED");

        }
    }
        
	/**
	 * <p>
	 * <b> This Method provides the code for performing Mouse Hover operations.</b>
	 * @param  element  as Strings.
	 * </p>
	 */
    public static void mouseHover(final String hoverElement) throws Exception {

        try {
            Actions builder = new Actions(BaseClass.driver);
            Utils.implicitWait(60);
            WebElement element = BaseClass.driver.findElement(OR.getLocator(hoverElement));
            builder.moveToElement(element).build().perform();
            Thread.sleep(1000);

        } catch (Exception e) {
            System.out.println(e.getMessage());
            Log.info("In selectTab Method : " + e.getMessage());
            HtmlReporter.eLog("Class Common_Functions | Method actionHover | Exception", Utils.getMethodName(), e.getMessage(),
                "FAILED");
        }
    }

    
    public static void calender(final String element, final String data) throws Exception {
        try {


            WebElement calender = BaseClass.driver.findElement(OR.getLocator(element));
            calender.sendKeys(data);
            calender.sendKeys(Keys.TAB);

            Thread.sleep(3000);
            HtmlReporter.eLog("In calender", "calender", "calender", "PASSED", "");

        } catch (Exception e) {
            HtmlReporter.eLog("Class Common_Functions | Method calender | Exception", Utils.getMethodName(), e.getMessage(), "FAILED");
            e.printStackTrace();
        }
    }
    
	/**
	 * <p>
	 * <b> This Method provides the code for performing Keyboard actions.</b>
	 * @param  element  as Strings.
	 * </p>
	 */
    //For perfoming Enter key from Keyboard
    public static void enterKey(String element) throws Exception {
        try {

        	Common_Functions.element(element).sendKeys(Keys.RETURN);

        } catch (Exception e) {
            HtmlReporter.eLog("Class Common_Functions | Method enterKey | Exception", Utils.getMethodName(), e.getMessage(), "FAILED");
            e.printStackTrace();
        }
    }
    /**
	 * <p>
	 * <b> This Method provides the code for performing Keyboard actions.</b>
	 * @param  element  as Strings.
	 * </p>
	 */
   // For perfoming Tab key from Keyboard
    public static void tabKey(String element) throws Exception {
        try {

          Common_Functions.element(element).sendKeys(Keys.ENTER);

        } catch (Exception e) {
            HtmlReporter.eLog("Class Common_Functions | Method tabKey | Exception", Utils.getMethodName(), e.getMessage(), "FAILED");
            e.printStackTrace();
        }
    }
    
    /**
	 * <p>
	 * <b> This Method provides the code for performing Scrolling actions.</b>
	 * @param  element  as Strings.
	 * </p>
	 */
    public static void scroll(final String scrollBy,WebElement element) throws Exception {

        try {
        	
        	JavascriptExecutor js = (JavascriptExecutor)driver;
           
        	switch (scrollBy) {
            case "down":
            	js.executeScript("window.scrollBy(0,250)", "");
                break;
            case "up":
            	js.executeScript("window.scrollBy(0,-250)", "");
                break;
            case "element":
            	js.executeScript("arguments[0].scrollIntoView(true);",element);
                break;
            }

        } catch (Exception e) {
            System.out.println(e.getMessage());
            Log.info("In scroll Method : " + e.getMessage());
            HtmlReporter.eLog("Class Common_Functions | Method scroll | Exception", Utils.getMethodName(), e.getMessage(),
                "FAILED");
        }
    }
    
    /**
	 * <p>
	 * <b> This Method provides the code for performing Drag and Drop Operations.</b>
	 * @param  element  as Strings.
	 * </p>
	 */
    public static void dragAndDrop(String element) throws Exception {

        try {
        	
        	Actions act=new Actions(driver);
        	WebElement drag=driver.findElement(OR.getLocator(element));
        	WebElement drop=driver.findElement(OR.getLocator(element));
        	act.dragAndDrop(drag, drop).build().perform();

        } catch (Exception e) {
            System.out.println(e.getMessage());
            Log.info("In dragAndDrop Method : " + e.getMessage());
            HtmlReporter.eLog("Class Common_Functions | Method dragAndDrop | Exception", Utils.getMethodName(), e.getMessage(),
                "FAILED");
        }
    }
    
    /**
	 * <p>
	 * <b> This Method provides the code for entering Text using JavaSript.</b>
	 * @param  element  as Strings.
	 * </p>
	 */
    public static void  jscriptTextbox(WebElement element, String data) throws Exception
	{
		
		JavascriptExecutor myExecutor = ((JavascriptExecutor) driver);
		myExecutor.executeScript("arguments[0].value='"+data+"';", element);
		//Thread.sleep(3000);
		
	}


    // *******************************************************************************************************************************************************
    // Validations Code
    // *******************************************************************************************************************************************************

    /**
	 * <p>
	 * <b> This Method provides the code for Validating current page.</b>
	 * @param  element, compare data, msg for log  as Strings.
	 * @return flag
	 * </p>
	 */
    public static Boolean verifyCurrentPage(String element,String compareData,String msgForLog) throws Exception {
     
       
        	Utils.implicitWait(30);
            String text = BaseClass.driver.findElement(OR.getLocator(element)).getText();
            Boolean flag=false;
            
            if(text.equalsIgnoreCase(compareData))
        	{
            	flag=true;
        		System.out.println(msgForLog+" validation Text: "+text);
        		HtmlReporter.eLog("Verify the "+msgForLog+" is Landed",
                        "The "+msgForLog+" should display", "The "+msgForLog+" is displayed", "PASSED");
        	}else
        	{       System.out.println(msgForLog+"is not displayed "+text);
        		HtmlReporter.eLog("Verify the "+msgForLog+" is Landed",
                        "The "+msgForLog+" should display", "The "+msgForLog+" is not displayed", "FAILED");
        	}
            
            return flag;
    }

    /**
	 * <p>
	 * <b> This Method provides the code for Validating current page Title.</b>
	 * @param  Title as Strings.
	 * @return flag
	 * </p>
	 */
    public static boolean verifyTitle(final String title) throws Exception {
        boolean bReturn = false;
        try {
        	String actualTitle=driver.getTitle();
        	
            if (BaseClass.driver.getTitle().equalsIgnoreCase(title)) {
                HtmlReporter.eLog("Verify the title of the page",
                    "Title of the page Should be: " +title,"Title of the page is : " +actualTitle, "PASSED");
                bReturn = true;
            } else {
            	
                HtmlReporter.eLog("Verify the title of the page",
                		"Title of the page Should be: " +title,"Title of the page is : " +actualTitle, "FAILED");
                TestngTest.tearDown();
            }
        } catch (Exception e) {
            HtmlReporter.eLog("Verify the title of the page", "Expected: " + OR.propertyFile(OR.ElementProp_File).getProperty("title"),
                BaseClass.driver.getTitle(), "FAILED");
        }

        return bReturn;
    }
    
    /**
	 * <p>
	 * <b> This Method provides the code for Validating the element is Displayed.</b>
	 * @param  element,data as Strings.
	 * @return flag
	 * </p>
	 */
    public static boolean isDisplayed(final String element, String data) throws Exception  {

    
            Utils.implicitWait(30);
            boolean displayed=driver.findElement(OR.getLocator(element)).isDisplayed();
            
            if (displayed) {
                HtmlReporter.eLog("Verify the "+data+" is displayed",
                    "The "+data+" should display", "The "+data+" is displayed", "PASSED");
                System.out.println("The "+data+" is displayed");
            } else {
                HtmlReporter.eLog("Verify the "+data+" is displayed",
                    "The "+data+" should display", 
                    "The should display is not displayed", "FAILED");
                System.out.println("The "+data+" is not displayed");
            }
            return displayed;
        
    }
    
    /**
	 * <p>
	 * <b> This Method provides the code for Validating the element is Enabled.</b>
	 * @param  element,data as Strings.
	 * @return flag
	 * </p>
	 */
    public static boolean isEnabled(final String element,String data) throws Exception  {

        
        Utils.implicitWait(30);
        boolean enabled=driver.findElement(OR.getLocator(element)).isEnabled();
        
        if (enabled) {
            HtmlReporter.eLog("Verify the "+data+" is enabled",
                "The "+data+" should enable", "the "+data+" is enabled", "PASSED");
            System.out.println("The "+data+" is enabled");
        } else {
            HtmlReporter.eLog("Verify the "+data+" is enabled",
                "The "+data+" should enable", 
                "The "+data+" is not enabled", "FAILED");
            System.out.println("The "+data+" is not enabled");
        }
        return enabled;
}
    
    /**
	 * <p>
	 * <b> This Method provides the code for Validating the element is Selected.</b>
	 * @param  element,data as Strings.
	 * @return flag
	 * </p>
	 */
public static boolean isSelected(final String element,String data) throws Exception  {

        
        Utils.implicitWait(30);
        boolean selected=driver.findElement(OR.getLocator(element)).isSelected();
        
        if (selected) {
            HtmlReporter.eLog("Verify the "+data+" is selected",
                "The "+data+" should select", "the "+data+" is selected", "PASSED");
            System.out.println("The "+data+" is selected");
        } else {
            HtmlReporter.eLog("Verify the "+data+" is selected",
                "The "+data+" should select", 
                "The "+data+" is not selected", "FAILED");
            System.out.println("The "+data+" is not selected");
        }
        return selected;
}

/**
 * <p>
 * <b> This Method provides the code for Validating the element is not displayed.</b>
 * @param  element,data as Strings.
 * @return flag
 * </p>
 */
public static boolean isNotDisplayed(final String element, final String data) throws Exception {

    Utils.implicitWait(30);
    boolean displayed = BaseClass.driver.findElement(OR.getLocator(element)).isDisplayed();

    if (displayed) {
        HtmlReporter.eLog("Verify the " + data + " is displayed", "The " + data + " should display",
            "The should display is not displayed", "FAILED");
        System.out.println("The " + data + " is displayed");

    } else {
        HtmlReporter.eLog("Verify the " + data + " is displayed", "The " + data + " should display", "the " + data
            + " is displayed", "PASSED");
        System.out.println("The " + data + " is not displayed");
    }
    return displayed;
} 

/**
 * <p>
 * <b> This Method provides the code for Validating the element is disabled.</b>
 * @param  element,data as Strings.
 * @return flag
 * </p>
 */
public static boolean isDisabled(final String element, final String data) throws Exception {

    Utils.implicitWait(30);
    boolean enabled = BaseClass.driver.findElement(OR.getLocator(element)).isEnabled();

    if (enabled) {
        HtmlReporter.eLog("Verify the " + data + " is disabled", "The " + data + " should disable", "The " + data
            + " is not disabled", "FAILED");
        System.out.println("The " + data + " is not disabled");

    } else {
        HtmlReporter.eLog("Verify the " + data + " is disabled", "The " + data + " should disable", "the " + data
            + " is disabled", "PASSED");
        System.out.println("The " + data + " is disabled");
    }
    return enabled;
} 

/**
 * <p>
 * <b> This Method provides the code for Validation to compare two Array Lists.</b>
 * @param  Lists as Strings.
 * </p>
 */
public static void compareTwoListValues(List <String> firstSet,List <String> secondSet) throws Exception
{
		for(int i=0; i<=firstSet.size()-1;++i)
	{
		if(firstSet.get(i).equals(secondSet.get(i)))
		{
			System.out.println(firstSet.get(i) +" "+secondSet.get(i));
			System.out.println("Results are fine");
			HtmlReporter.eLog("Verify the updation validation", "field before :"+firstSet.get(i), "field after :"+secondSet.get(i),"PASSED");
                    
		}
		else if(!firstSet.get(i).equals(secondSet.get(i)))
		{
			System.out.println(firstSet.get(i) +" "+secondSet.get(i));
			System.out.println("Results are not fine");
			HtmlReporter.eLog("Verify the updation validation", "field before :"+firstSet.get(i)+" -- "+"field after :"+secondSet.get(i), "field after :"+secondSet.get(i),"FAILED");
		}
	}

}

/**
 * <p>
 * <b> This Method provides the code for Validating selected item in dropdown.</b>
 * @param  Locator as Strings.
 * @return selected value
 * </p>
 */

public static String getDropdownValue(String locator) throws Exception {
	
	WebElement element = Common_Functions.element(locator);
			//driver.findElement(By.xpath(".//*[@id='languageControl']"));
	   Select select = new Select(element);
	   WebElement tmp = select.getFirstSelectedOption();
	   System.out.println("Selected Text :"+tmp.getText() );
	   return tmp.getText();  
	}

    // ********************************************************************************************************************************************************************************

    public static void checkValErrorList(final String errorList, final String[] valErrorMsgs) {
        for (int i = 0; i < valErrorMsgs.length; i++) {
            Assert.assertTrue(errorList.contains(valErrorMsgs[i]), "Incorrect Validation Message " + i);
        }
    }

    public static void checkEqualsStrings(final String[] actual, final String[] expected) {
        for (int i = 0; i < actual.length; i++) {
            Log.debug("Actual: " + actual[i] + " Expected: " + expected[i]);
            Assert.assertEquals(actual[i], expected[i],
                "Incorrect string " + i + " - Actual: " + actual[i] + " Expected: " + expected[i]);
        }
    }

    public static void checkEqualsStrings(final ArrayList<String> actual, final ArrayList<String> expected) {
        for (int i = 0; i < actual.size(); i++) {
            Log.debug("Actual: " + actual.get(i) + " E xpected: " + expected.get(i));
            Assert.assertEquals(actual.get(i), expected.get(i),
                "Incorrect string " + i + " - Actual: " + actual.get(i) + " Expected: " + expected.get(i));
        }
    }

    public static void checkPageTitle(final String title) throws Exception {
        String actualTitle = BaseClass.driver.getTitle();
        Assert.assertTrue(BaseClass.driver.getTitle().contains(title),
            "Expected: " + title + ", Actual: " + BaseClass.driver.getTitle());

        HtmlReporter.eLog("Verify the title of the page", "Expected: " + OR.propertyFile(OR.ElementProp_File).getProperty("title"),
            actualTitle, "Info");
    }

    public static void checkElementVisible(final By locator, final String message) {
        Assert.assertTrue(BaseClass.driver.findElement(locator).isDisplayed(), message);
    }

    public static void checkElementVisible(final WebElement e, final String message) {
        Assert.assertTrue(e.isDisplayed(), message);
    }
    
    



    // *******************************************************************************************************************************************************
    // *******************************************************************************************************************************************************


}