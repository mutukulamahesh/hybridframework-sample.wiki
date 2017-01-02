import org.testng.IRetryAnalyzer;
import org.testng.ITestResult;

// implement IRetryAnalyzer interface

public class FailedTestCasses implements IRetryAnalyzer {

    int minretryCount = 0;
    int maxretryCount = 2;

    public boolean retry(final ITestResult result) {

        if (this.minretryCount <= this.maxretryCount) {

            System.out.println("Following test is failing====" + result.getName());
            System.out.println("Retrying the test Count is=== " + (this.minretryCount + 1));
            this.minretryCount++;
            return true;
        }
        return false;
    }

}


 @Test(priority = 1, retryAnalyzer = FailedTestCasses.class)