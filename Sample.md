package utility;

import java.text.DateFormat;
import java.text.SimpleDateFormat;
import java.util.Date;

import org.apache.log4j.Logger;

/**
 * <p>
 * <b> TODO : Insert description of the class's responsibility/role. </b>
 * </p>
 */
public class Log {

    public static Logger Logg = Logger.getLogger(Log.class.getName());

    public static void startTestCase(final String sTestCaseName)

    {
        DateFormat dateFormat = new SimpleDateFormat("dd-MM-yyyy_HH-mm-ss");
        Date date = new Date();

        Log.Logg.info("************************************************************************************************");
        Log.Logg.info("************************************************************************************************");
        Log.Logg.info("     $$$$$$$$$$$$$$$$$$    " + sTestCaseName + " @ " + dateFormat.format(date) + "   $$$$$$$$$$$$$$$$$   ");
        Log.Logg.info("************************************************************************************************");
        Log.Logg.info("************************************************************************************************");

    }

    public static void endTestCaseName(final String sTestCaseName) {

        DateFormat dateFormat = new SimpleDateFormat("dd-MM-yyyy_HH-mm-ss");
        Date date = new Date();

        Log.Logg.info("************************************************************************************************");
        Log.Logg.info("************************************************************************************************");
        Log.Logg.info("     $$$$$$$$$$  " + "  E-N-D of " + sTestCaseName + " @ " + dateFormat.format(date) + " $$$$$$$$$$$$     ");
        Log.Logg.info("************************************************************************************************");
        Log.Logg.info("************************************************************************************************");
        Log.Logg.info(" ");
        Log.Logg.info(" ");
        Log.Logg.info(" ");
    }

    public static void info(final String message) {
        Log.Logg.info(message);
    }

    public static void warn(final String message) {
        Log.Logg.warn(message);
    }

    public static void error(final String message) {
        Log.Logg.error(message);
    }

    public static void fatal(final String message) {
        Log.Logg.fatal(message);
    }

    public static void debug(final String message) {
        Log.Logg.debug(message);
    }

}
