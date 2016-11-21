package utility;


import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.util.Calendar;

import org.apache.poi.common.usermodel.Hyperlink;
import org.apache.poi.ss.usermodel.Cell;
import org.apache.poi.ss.usermodel.CellStyle;
import org.apache.poi.ss.usermodel.DateUtil;
import org.apache.poi.ss.usermodel.Font;
import org.apache.poi.ss.usermodel.IndexedColors;
import org.apache.poi.xssf.usermodel.XSSFCell;
import org.apache.poi.xssf.usermodel.XSSFCreationHelper;
import org.apache.poi.xssf.usermodel.XSSFFont;
import org.apache.poi.xssf.usermodel.XSSFHyperlink;
import org.apache.poi.xssf.usermodel.XSSFRow;
import org.apache.poi.xssf.usermodel.XSSFSheet;
import org.apache.poi.xssf.usermodel.XSSFWorkbook;


public class ExcelUtils {
    public static String path;
    public static FileInputStream fis = null;
    public static FileOutputStream fileOut = null;
    private static XSSFWorkbook workbook = null;
    private static XSSFSheet sheet = null;
    private static XSSFRow row = null;
    private static XSSFCell cell = null;

    public static void setExcelFile(final String path) {

        ExcelUtils.path = path;
        try {
            ExcelUtils.fis = new FileInputStream(path);
            ExcelUtils.workbook = new XSSFWorkbook(ExcelUtils.fis);
            ExcelUtils.sheet = ExcelUtils.workbook.getSheetAt(0);
            System.out.println("excel intiated.." + ExcelUtils.sheet.getSheetName());
            ExcelUtils.fis.close();
        } catch (Exception e) {
            e.printStackTrace();
        }

    }

    public int getColumnCount(final String sheetName) {
        if (!isSheetExist(sheetName)) {
            return -1;
        }

        ExcelUtils.sheet = ExcelUtils.workbook.getSheet(sheetName);
        ExcelUtils.row = ExcelUtils.sheet.getRow(0);

        if (ExcelUtils.row == null) {
            return -1;
        }

        return ExcelUtils.row.getLastCellNum();


    }

    public static int getRowCount(final String sheetName) {
        int index = ExcelUtils.workbook.getSheetIndex(sheetName);
        if (index == -1) {
            return 0;
        } else {
            ExcelUtils.sheet = ExcelUtils.workbook.getSheetAt(index);
            int number = ExcelUtils.sheet.getLastRowNum() + 1;
            return number;
        }

    }

    public int getCellRowNum(final String sheetName, final String colName, final String cellValue) {

        for (int i = 2; i <= getRowCount(sheetName); i++) {
            if (getCellData(sheetName, colName, i).equalsIgnoreCase(cellValue)) {
                return i;
            }
        }
        return -1;

    }

    public static String getCellData(final String sheetName, final String colName, final int rowNum) {
        try {
            if (rowNum <= 0) {
                return "";
            }

            int index = ExcelUtils.workbook.getSheetIndex(sheetName);
            int col_Num = -1;
            if (index == -1) {
                return "";
            }

            ExcelUtils.sheet = ExcelUtils.workbook.getSheetAt(index);
            ExcelUtils.row = ExcelUtils.sheet.getRow(0);
            for (int i = 0; i < ExcelUtils.row.getLastCellNum(); i++) {
                if (ExcelUtils.row.getCell(i).getStringCellValue().trim().equals(colName.trim())) {
                    col_Num = i;
                }
            }
            if (col_Num == -1) {
                return "";
            }

            ExcelUtils.sheet = ExcelUtils.workbook.getSheetAt(index);
            ExcelUtils.row = ExcelUtils.sheet.getRow(rowNum - 1);
            if (ExcelUtils.row == null) {
                return "";
            }
            ExcelUtils.cell = ExcelUtils.row.getCell(col_Num);

            if (ExcelUtils.cell == null) {
                return "";
            }
            if (ExcelUtils.cell.getCellType() == Cell.CELL_TYPE_STRING) {
                return ExcelUtils.cell.getStringCellValue();
            } else if (ExcelUtils.cell.getCellType() == Cell.CELL_TYPE_NUMERIC
                || ExcelUtils.cell.getCellType() == Cell.CELL_TYPE_FORMULA) {

                String cellText = String.valueOf(ExcelUtils.cell.getNumericCellValue());
                if (DateUtil.isCellDateFormatted(ExcelUtils.cell)) {
                    // format in form of M/D/YY
                    double d = ExcelUtils.cell.getNumericCellValue();

                    Calendar cal = Calendar.getInstance();
                    cal.setTime(DateUtil.getJavaDate(d));
                    cellText = (String.valueOf(cal.get(Calendar.YEAR))).substring(2);
                    cellText = cal.get(Calendar.DAY_OF_MONTH) + "/" + cal.get(Calendar.MONTH) + 1 + "/" + cellText;
                }

                return cellText;
            } else if (ExcelUtils.cell.getCellType() == Cell.CELL_TYPE_BLANK) {
                return "";
            } else {
                return String.valueOf(ExcelUtils.cell.getBooleanCellValue());
            }

        } catch (Exception e) {

            e.printStackTrace();
            return "row " + rowNum + " or column " + colName + " does not exist in xls";
        }
    }

    public String getCellData(final String sheetName, final int colNum, final int rowNum) {
        try {
            if (rowNum <= 0) {
                return "";
            }

            int index = ExcelUtils.workbook.getSheetIndex(sheetName);

            if (index == -1) {
                return "";
            }


            ExcelUtils.sheet = ExcelUtils.workbook.getSheetAt(index);
            ExcelUtils.row = ExcelUtils.sheet.getRow(rowNum - 1);
            if (ExcelUtils.row == null) {
                return "";
            }
            ExcelUtils.cell = ExcelUtils.row.getCell(colNum);
            if (ExcelUtils.cell == null) {
                return "";
            }

            if (ExcelUtils.cell.getCellType() == Cell.CELL_TYPE_STRING) {
                return ExcelUtils.cell.getStringCellValue();
            } else if (ExcelUtils.cell.getCellType() == Cell.CELL_TYPE_NUMERIC
                || ExcelUtils.cell.getCellType() == Cell.CELL_TYPE_FORMULA) {

                String cellText = String.valueOf(ExcelUtils.cell.getNumericCellValue());
                if (DateUtil.isCellDateFormatted(ExcelUtils.cell)) {
                    // format in form of M/D/YY
                    double d = ExcelUtils.cell.getNumericCellValue();

                    Calendar cal = Calendar.getInstance();
                    cal.setTime(DateUtil.getJavaDate(d));
                    cellText = (String.valueOf(cal.get(Calendar.YEAR))).substring(2);
                    cellText = cal.get(Calendar.MONTH) + 1 + "/" + cal.get(Calendar.DAY_OF_MONTH) + "/" + cellText;
                }


                return cellText;
            } else if (ExcelUtils.cell.getCellType() == Cell.CELL_TYPE_BLANK) {
                return "";
            } else {
                return String.valueOf(ExcelUtils.cell.getBooleanCellValue());
            }
        } catch (Exception e) {

            e.printStackTrace();
            return "row " + rowNum + " or column " + colNum + " does not exist  in xls";
        }
    }

    public static boolean setCellData(final String sheetName, final String colName, final int rowNum, final String data) {
        try {
            ExcelUtils.fis = new FileInputStream(ExcelUtils.path);
            ExcelUtils.workbook = new XSSFWorkbook(ExcelUtils.fis);

            if (rowNum <= 0) {
                return false;
            }

            int index = ExcelUtils.workbook.getSheetIndex(sheetName);
            int colNum = -1;
            if (index == -1) {
                return false;
            }


            ExcelUtils.sheet = ExcelUtils.workbook.getSheetAt(index);


            ExcelUtils.row = ExcelUtils.sheet.getRow(0);
            for (int i = 0; i < ExcelUtils.row.getLastCellNum(); i++) {
                if (ExcelUtils.row.getCell(i).getStringCellValue().trim().equals(colName)) {
                    colNum = i;
                }
            }
            if (colNum == -1) {
                return false;
            }

            ExcelUtils.sheet.autoSizeColumn(colNum);
            ExcelUtils.row = ExcelUtils.sheet.getRow(rowNum - 1);
            if (ExcelUtils.row == null) {
                ExcelUtils.row = ExcelUtils.sheet.createRow(rowNum - 1);
            }

            ExcelUtils.cell = ExcelUtils.row.getCell(colNum);
            if (ExcelUtils.cell == null) {
                ExcelUtils.cell = ExcelUtils.row.createCell(colNum);
            }

            ExcelUtils.cell.setCellValue(data);

            ExcelUtils.fileOut = new FileOutputStream(ExcelUtils.path);

            ExcelUtils.workbook.write(ExcelUtils.fileOut);

            ExcelUtils.fileOut.close();

        } catch (Exception e) {
            e.printStackTrace();
            return false;
        }
        return true;
    }


    public boolean setCellData(final String sheetName, final String colName, final int rowNum, final String data,
        final String url) {

        try {
            ExcelUtils.fis = new FileInputStream(ExcelUtils.path);
            ExcelUtils.workbook = new XSSFWorkbook(ExcelUtils.fis);

            if (rowNum <= 0) {
                return false;
            }

            int index = ExcelUtils.workbook.getSheetIndex(sheetName);
            int colNum = -1;
            if (index == -1) {
                return false;
            }


            ExcelUtils.sheet = ExcelUtils.workbook.getSheetAt(index);

            ExcelUtils.row = ExcelUtils.sheet.getRow(0);
            for (int i = 0; i < ExcelUtils.row.getLastCellNum(); i++) {
                if (ExcelUtils.row.getCell(i).getStringCellValue().trim().equalsIgnoreCase(colName)) {
                    colNum = i;
                }
            }

            if (colNum == -1) {
                return false;
            }
            ExcelUtils.sheet.autoSizeColumn(colNum);
            ExcelUtils.row = ExcelUtils.sheet.getRow(rowNum - 1);
            if (ExcelUtils.row == null) {
                ExcelUtils.row = ExcelUtils.sheet.createRow(rowNum - 1);
            }

            ExcelUtils.cell = ExcelUtils.row.getCell(colNum);
            if (ExcelUtils.cell == null) {
                ExcelUtils.cell = ExcelUtils.row.createCell(colNum);
            }

            ExcelUtils.cell.setCellValue(data);
            XSSFCreationHelper createHelper = ExcelUtils.workbook.getCreationHelper();
            CellStyle hlink_style = ExcelUtils.workbook.createCellStyle();
            XSSFFont hlink_font = ExcelUtils.workbook.createFont();
            hlink_font.setUnderline(Font.U_SINGLE);
            hlink_font.setColor(IndexedColors.BLUE.getIndex());
            hlink_style.setFont(hlink_font);

            XSSFHyperlink link = createHelper.createHyperlink(Hyperlink.LINK_FILE);
            link.setAddress(url);
            ExcelUtils.cell.setHyperlink(link);
            ExcelUtils.cell.setCellStyle(hlink_style);

            ExcelUtils.fileOut = new FileOutputStream(ExcelUtils.path);
            ExcelUtils.workbook.write(ExcelUtils.fileOut);

            ExcelUtils.fileOut.close();

        } catch (Exception e) {
            e.printStackTrace();
            return false;
        }
        return true;
    }


    public boolean isSheetExist(final String sheetName) {
        int index = ExcelUtils.workbook.getSheetIndex(sheetName);
        if (index == -1) {
            index = ExcelUtils.workbook.getSheetIndex(sheetName.toUpperCase());
            if (index == -1) {
                return false;
            } else {
                return true;
            }
        } else {
            return true;
        }
    }


}