/**
 * ''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''
 *
 * @Script Name : Common_Functions
 * @Script Description : This Class contains all the methods which are common
 *         resuable funtions in selenium actions.
 * @Script Author : CARM Testing Team
 * @Testcases Covered :
 * @CreationDate : 26-10-2016
 * @Last Updated Date : 26-10-2016
 * @Pre-Requisite :
 * @Libraries : Selenium WebDriver, Java, Testng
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
package utility;

import java.util.Iterator;
import java.util.Set;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.support.ui.Select;

import ApplicationModules.BaseClass;

/**
 * <p>
 * <b> TODO : Insert description of the class's responsibility/role. </b>
 * </p>
 */
public class Common_Functions extends BaseClass {

    /**
     * <p>
     * <b> TODO : Insert description of the method's responsibility/role. </b>
     * </p>
     *
     * @param driver
     * @throws Exception
     */
    public Common_Functions(final WebDriver driver) throws Exception {
        super(driver, Utils.getClassName());
        // TODO Auto-generated constructor stub
    }
    // Utils.locatorValue(locator, object)

    public static void click(final String locator, final String object) {

        try {
            Utils.implicitWait(30);
            BaseClass.driver.findElement(Utils.locatorValue(locator, object)).click();
        } catch (Exception e) {
            System.out.println(e.getMessage());
            Log.info("In Click Method : " + e.getMessage());
        }
        // return object;
    }

    public static String textBox(final String locator, final String object, final String data) {
        Log.info("Searching TextBox");
        try {
            Utils.implicitWait(30);
            BaseClass.driver.findElement(Utils.locatorValue(locator, object)).sendKeys(data);
        } catch (Exception e) {
            System.out.println(e.getMessage());
            Log.info("In TextBox Method : " + e.getMessage());
        }
        return object;
    }

    public static void textBox(final String locator, final String object, final int data) {
        Log.info("Searching TextBox");
        try {
            Utils.implicitWait(30);
            BaseClass.driver.findElement(Utils.locatorValue(locator, object)).sendKeys(String.valueOf(data));

        } catch (Exception e) {
            System.out.println(e.getMessage());
            Log.info("In TextBox Method : " + e.getMessage());
        }
        // return object;
    }

    public static String getText(final String locator, final String object) {

        try {
            Utils.implicitWait(30);
            String text = BaseClass.driver.findElement(Utils.locatorValue(locator, object)).getText();
            return text;

        } catch (Exception e) {
            System.out.println(e.getMessage());
            Log.info("In getText Method : " + e.getMessage());
        }
        return "";


    }

    public static String selectTab(final String locator, final String object) {

        try {
            Utils.implicitWait(30);
            BaseClass.driver.findElement(Utils.locatorValue(locator, object)).click();

        } catch (Exception e) {
            System.out.println(e.getMessage());
            Log.info("In selectTab Method : " + e.getMessage());
        }
        return object;
    }

    public static void Select_RmName(final String locator, final String object) {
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
        }

    }

    public static void popupWindow() {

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
        }

    }

    public static void dropDown(final String object, final String data) {
        Log.info("Searching Dropdown box");
        try {
            Utils.implicitWait(30);
            WebElement element = BaseClass.driver.findElement(By.id(object));
            Log.info("Drop Down found for the customer");
            Select dropdown = new Select(element);
            Thread.sleep(1000);
            dropdown.selectByVisibleText(data);
            Log.info("Selected " + data + " in the Drop Down");

            /*
             * List dropdownitems =
             * BaseClass.driver.findElements(By.id(object)); Log.info(
             * "Drop Down found for the customer"); int dropdownitems_Size =
             * dropdownitems.size(); System.out.println(
             * "Dropdown item size is:" + dropdownitems_Size); ((WebElement)
             * dropdownitems.get(6)).click(); Log.info(
             * "Selected Reports in the Drop Down");
             */


        } catch (Exception e) {
            System.out.println(e.getMessage());
            Log.info("In Select Method : " + e.getMessage());
        }

    }

    public static void dropDownByText(final String object, final String data) {
        Log.info("Searching Dropdown box");
        try {
            Utils.implicitWait(30);
            WebElement element = BaseClass.driver.findElement(By.xpath(object));
            Log.info("Drop Down found for the customer");
            Select dropdown = new Select(element);
            Thread.sleep(1000);
            dropdown.selectByVisibleText(data);
            Log.info("Selected " + data + " in the Drop Down");


        } catch (Exception e) {
            System.out.println(e.getMessage());
            Log.info("In Select Method : " + e.getMessage());
        }

    }

    public static void dropDownByIndex(final String object, final int data) {
        Log.info("Searching Dropdown box");
        try {
            Utils.implicitWait(30);
            WebElement element = BaseClass.driver.findElement(By.xpath(object));
            Log.info("Drop Down found for the customer");
            Select dropdown = new Select(element);
            Thread.sleep(1000);
            // int foo = Integer.parseInt(data);
            dropdown.selectByIndex(data);
            Log.info("Selected " + data + " in the Drop Down");


        } catch (Exception e) {
            System.out.println(e.getMessage());
            Log.info("In Select Method : " + e.getMessage());
        }

    }

    public static void dropDownByIndex_name(final String object, final int data) {
        Log.info("Searching Dropdown box");
        try {
            Utils.implicitWait(30);
            WebElement element = BaseClass.driver.findElement(By.name(object));
            Log.info("Drop Down found for the customer");
            Select dropdown = new Select(element);
            Thread.sleep(1000);
            dropdown.selectByIndex(data);
            Log.info("Selected " + data + " in the Drop Down");


        } catch (Exception e) {
            System.out.println(e.getMessage());
            Log.info("In Select Method : " + e.getMessage());
        }

    }

    public static void selectBy(final String locator, final String object, final int value, final String Case) {

        try {
            WebElement element = BaseClass.driver.findElement(Utils.locatorValue(locator, object));
            Select select = new Select(element);
            Thread.sleep(50);
            switch (Case) {
            case "selectByVisibleText":
                select.selectByVisibleText(String.valueOf(value));
                break;
            case "selectByIndex":
                select.selectByIndex(value);
                break;
            case "selectByValue":
                select.selectByValue(String.valueOf(value));
                break;
            }
        } catch (Exception e) {
            System.out.println(e.getMessage());

        }

    }


}
