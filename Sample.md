package ApplicationModules;

import org.testng.Reporter;

import ObjectRepositories.OR;
import Reports.HtmlReporter;
import utility.Common_Functions;
import utility.Utils;

/**
 * <p>
 * <b> TODO : Insert description of the class's responsibility/role. </b>
 * </p>
 */
public class SignInOut_Action {

    public static void SignIn_Execute(final String sUsername, final String sPassword) throws Exception {
        try {

            Utils.takeScreenshot(OR.signin);
            System.out.println("Sign in method started");

            Utils.implicitWait(30);
            Common_Functions.selectBy("id", "localeId", 1, "selectByIndex");
            Thread.sleep(3000);
            Utils.implicitWait(30);
            Common_Functions.selectBy("id", "languageControll", 1, "selectByIndex");


            Utils.implicitWait(30);
            Common_Functions.textBox(OR.id, OR.username_id, sUsername);
            Utils.Messages(" is entered in the Username text box", sUsername);

            Utils.implicitWait(30);
            Common_Functions.textBox(OR.id, OR.password_id, sPassword);
            Utils.Messages(" is entered in the Password text box", sPassword);

            Utils.implicitWait(30);
            Common_Functions.click(OR.id, OR.login_button_id);
            Utils.Messages("", "Click action is performed on login button.");

            Reporter.log("Sign in Action is successfully performed | ");
            HtmlReporter.eLog("Verify the Sign in ", "Expected-" + sUsername, "Actual-" + sUsername, "PASSED", "");
        } catch (Exception e) {

            HtmlReporter.eLog("Verify the Sign in", "Exception",
                "Class Utils | Method SignIn_Execute | Exception Des:" + e.getMessage(), "FAILED", "");

        }


    }


    public static void SignOut_Execute() throws Exception {
        try {
            Utils.implicitWait(30);
            Common_Functions.click(OR.xpath, OR.logoutmenu_xpath);
            Thread.sleep(1000);

            Utils.implicitWait(30);
            Common_Functions.click(OR.xpath, OR.logoutbutton_xpath);
            Utils.Messages("", "Click action is performed on logout button");
            Utils.takeScreenshot(OR.signout);

            HtmlReporter.eLog("Verify the Sign-Out ", "Sign Out", "Sign Out", "PASSED", "");
            Reporter.log("Signout Action is successfully performed");
        } catch (Exception e) {

            HtmlReporter.eLog("Verify the Sign-Out", "Exception",
                "Class Utils | Method SignIn_Execute | Exception Des:" + e.getMessage(), "FAILED", "");

        }


    }

}
