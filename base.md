public class BaseClass {
	

    public static WebDriver driver = null;
    public static boolean bResult;

    /**
	 * <p>
	 * <b> This Method provides the code related to SignIn functionality.</b>
     * @param  driver parameter as WebDriver Object to provide object to the whole project  
	 * </p>
	 */
    public BaseClass(final WebDriver driver) {
    	
        BaseClass.driver = driver;
        BaseClass.bResult = true;
    }


}