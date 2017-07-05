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
            HtmlReporter.eLog("Class Common_Functions  | Method element | Exception", Utils.getMethodName(), e.getMessage().trim(),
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
            HtmlReporter.eLog("Class Common_Functions  | Method element | Exception", Utils.getMethodName(), e.getMessage().trim(),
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
            HtmlReporter.eLog("Class Common_Functions  | Method click | Exception", Utils.getMethodName(), e.toString(),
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
            HtmlReporter.eLog("Class Common_Functions  | Method click | Exception", Utils.getMethodName(), e.getMessage().trim(),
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
           // HtmlReporter.eLog("Verify " + methodName + " Tab", "In " + Utils.getMethodName(), "In " + Utils.getMethodName(),"PASSED");
                
        } catch (Exception e) {
            System.out.println(e.getMessage());
            Log.info("In Click Method : " + e.getMessage());
            //HtmlReporter.eLog("Class" + methodName + " | Method click | Exception", Utils.getMethodName(), e.getMessage().trim(),"FAILED");
                
        }
        // return object;
    }
    
    public static void click(final WebElement element,Boolean validate) throws IOException, Exception {

        try {
        	
            JavascriptExecutor executor = (JavascriptExecutor)driver;
            executor.executeScript("arguments[0].click();", element);

        } catch (Exception e) {
            System.out.println(e.getMessage());
            Log.info("In Click Method : " + e.getMessage());
            HtmlReporter.eLog("Class Common_Functions  | Method click | Exception", Utils.getMethodName(), e.getMessage().trim(),
                "FAILED");
        }
    }
    
    public static void clear(final String locator) throws IOException, Exception {

        try {
            Utils.implicitWait(30);
           BaseClass.driver.findElement(OR.getLocator(locator)).clear();

        } catch (Exception e) {
            System.out.println(e.getMessage());
            Log.info("In clear Method : " + e.getMessage());
            HtmlReporter.eLog("Class Common_Functions  | Method clear | Exception", Utils.getMethodName(), e.getMessage().trim(),
                "FAILED");
        }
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
            HtmlReporter.eLog("Class Common_Functions | Method textBox | Exception", Utils.getMethodName(), e.getMessage().trim(),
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
            HtmlReporter.eLog("Class Common_Functions | Method textBox | Exception", Utils.getMethodName(), e.getMessage().trim(),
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
            HtmlReporter.eLog("Verify " + methodName, "Should be in " + methodName, "In " + methodName, "PASSED");

        } catch (Exception e) {
            System.out.println(e.getMessage());
            Log.info("In selectTab Method : " + e.getMessage());
            HtmlReporter.eLog("Class Common_Functions | Method selectTab | Exception", Utils.getMethodName(), e.getMessage().trim(),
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
            HtmlReporter.eLog("Class Common_Functions | Method popupWindow | Exception", Utils.getMethodName(), e.getMessage().trim(),
                "FAILED");
        }

    }


 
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
            HtmlReporter.eLog("Class Common_Functions | Method selectBy | Exception", Utils.getMethodName(), e.getMessage().trim(),
                "FAILED");

        }
    }
    
    public static List<WebElement>selectByAllOptions(final String locator) throws IOException, Exception {

        try {
            // WebElement element =
            // BaseClass.driver.findElement(Utils.locatorValue(locator,
            // object));
            WebElement element = BaseClass.driver.findElement(OR.getLocator(locator));
            Select select = new Select(element);
            List<WebElement> allOptions = select.getOptions();
            for(WebElement option : allOptions )
            {
            	System.out.println("All options in the list : "+ option.getText());
            }
            return allOptions;
            
        } catch (Exception e) {
            System.out.println(e.getMessage());
            Log.info("In selectBy Method : " + e.getMessage());
            HtmlReporter.eLog("Class Common_Functions | Method selectBy | Exception", Utils.getMethodName(), e.getMessage().trim(),
                "FAILED");

        }
		return null;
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
            HtmlReporter.eLog("Class Common_Functions | Method actionHover | Exception", Utils.getMethodName(), e.getMessage().trim(),
                "FAILED");
        }
    }

    public static String xpath(String ele1,String data,String ele2) throws Exception {
    String xpath = ele1 + data+ele2 ;
    //OR.propertyFile(OR.ElementProp_File).getProperty("last")
    //OR.propertyFile(OR.ElementProp_File).getProperty("search")
            
        System.out.println("xpath: " + xpath);
		return xpath;
    }
    public static void calender(final String element, final String data) throws Exception {
        try {


            WebElement calender = BaseClass.driver.findElement(OR.getLocator(element));
            calender.sendKeys(data);
            calender.sendKeys(Keys.TAB);

            Thread.sleep(3000);
            HtmlReporter.eLog("In calender", "calender", "calender", "PASSED", "");

        } catch (Exception e) {
            HtmlReporter.eLog("Class Common_Functions | Method calender | Exception", Utils.getMethodName(), e.getMessage().trim(), "FAILED");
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
            HtmlReporter.eLog("Class Common_Functions | Method enterKey | Exception", Utils.getMethodName(), e.getMessage().trim(), "FAILED");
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
            HtmlReporter.eLog("Class Common_Functions | Method tabKey | Exception", Utils.getMethodName(), e.getMessage().trim(), "FAILED");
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
            HtmlReporter.eLog("Class Common_Functions | Method scroll | Exception", Utils.getMethodName(), e.getMessage().trim(),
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
            HtmlReporter.eLog("Class Common_Functions | Method dragAndDrop | Exception", Utils.getMethodName(), e.getMessage().trim(),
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
public static Boolean compareTwoListValues(List <String> firstSet,List <String> secondSet) throws Exception
{
	    Boolean flag=false;
		for(int i=0; i<=firstSet.size()-1;++i)
	{
		if(firstSet.get(i).equals(secondSet.get(i)))
		{
			flag =true;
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
		return flag;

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

public static void addingComma(int value)
{
	DecimalFormat df = new DecimalFormat("#,###");
	System.out.println(df.format(value));
}

    // ********************************************************************************************************************************************************************************

  
    // *******************************************************************************************************************************************************
    // *******************************************************************************************************************************************************


    public static void dynmaicList(String element,String tag,String data) throws Exception
    {
    	WebElement baseTable = Common_Functions.element(element);
        for (int i = 0; i <= 30; ++i) {
            List<WebElement> tableRows = baseTable.findElements(By.tagName(tag));
            System.out.println("Table Rows: "+ tableRows.get(i).getText());
            System.out.println("header coloumn : " + tableRows.get(i).getText());
            if (tableRows.get(i).getText().contains(data)) 
            {
                tableRows.get(i).click();
                System.out.println("Selected Collateral Type: "+ tableRows.get(i).getText());
                break;
            }
        }
    }
    
    public static void remoteDriver(String element, String data)
    {
    	RemoteWebDriver r=(RemoteWebDriver) driver;
    	String s1="document.getElementById('"+element+"').value='"+data+"'";
    	r.executeScript(s1);
    }
    
    /*
    public static Boolean isExists(String element) throws Exception
    
    {
    	Boolean flag=false;
    	
    	if(!driver.findElements(By.xpath(OR.propertyFile(OR.ElementProp_File).getProperty(element))).isEmpty())  
    	{
    		System.out.println("Element is present..");
    		flag=true;
        }
    	else
    	{
    		System.out.println("No Element is present..");
        }
    	return flag;
    }
    */
    
public static Boolean isExists(String element) throws Exception
    
    {
	
	List <WebElement> ele= driver.findElements(OR.getLocator(element));
    	Boolean flag=false;
    	
    	if(!ele.isEmpty())  
    	{
    		System.out.println("Element is present..");
    		flag=true;
        }
    	else
    	{
    		System.out.println("No Element is present..");
        }
    	return flag;
    }
    
    public static Boolean validateHeader(String element, String tag, List <String> secondSet) throws Exception
    
      {
        List<String> firstSet = new ArrayList<String>();
        
    	WebElement baseTable = Common_Functions.element(element);
      	List<WebElement> list = baseTable.findElements(By.tagName(tag));
      	int iSize=list.size();
      	System.out.println("List Size : "+iSize);
        for (int i = 1; i < iSize-1; ++i) 
        {
            System.out.println("Table Rows: "+ list.get(i).getText());
            firstSet.add(list.get(i).getText());
        }
        
        Boolean flag=false;
        for(int i=0; i<=firstSet.size()-1;++i)
    	{
    		if(firstSet.get(i).equals(secondSet.get(i)))
    		{
    			flag =true;
    			System.out.println(firstSet.get(i) +" "+secondSet.get(i));
    			System.out.println("Results are fine");
    			HtmlReporter.eLog("Verify the Header validation", "field Header Validation :"+firstSet.get(i), "field Header Validation :"+secondSet.get(i),"PASSED");
                        
    		}
    		else if(!firstSet.get(i).equals(secondSet.get(i)))
    		{
    			System.out.println(firstSet.get(i) +" "+secondSet.get(i));
    			System.out.println("Results are not fine");
    			HtmlReporter.eLog("Verify the Header validation", "field Header Validation :"+firstSet.get(i)+" -- "+"field Header Validation :"+secondSet.get(i), "field Validation :"+secondSet.get(i),"FAILED");
    		}
    	}
    		return flag;
    }
    
    public static void fabButton(String element) throws Exception 
	{
    	Utils.WebdriverWait(60, element, "presence");
		Common_Functions.click(element);
	}
    
       
}
