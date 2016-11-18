package ApplicationModules;

import org.openqa.selenium.WebDriver;

/**
 * <p>
 * <b> TODO : Insert description of the class's responsibility/role. </b>
 * </p>
 */
public class BaseClass {

    public static WebDriver driver = null;
    public static boolean bResult;
    public static String classname;

    public BaseClass(final WebDriver driver, final String classname) {
        BaseClass.driver = driver;
        BaseClass.bResult = true;
        BaseClass.classname = classname;
    }


}
