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