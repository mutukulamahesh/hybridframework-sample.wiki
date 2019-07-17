D:\qaautomation\ui\auto\CRMUIAuto\src\main\java\com\oracle\hgbu\opera\qaauto\ui\crm\component\profile

**ProfilePage.java**

public class ProfilePage extends Utils {

	static Map<String, String> profileMap = new HashMap<String, String>();

	public static void testData()
	{

	}

public static void profileBasicSearch(HashMap<String, String> profileMap) throws Exception {

		String testClassName = Utils.getClassName();
		String methodName = Utils.getMethodName();
		String ClientID="";
		String communicationValue="";
		String name = "";
		String FirstName = "";
		String Title = "";
		String newT = "";

		name = profileMap.get("Name");
		if(name==null) {
			name = "";
		}

		FirstName = profileMap.get("FirstName");
		if(FirstName==null) {
			FirstName = "";
		}


		Title = profileMap.get("Title");
		if(Title==null) {
			Title = "";
		}
		else {
			newT = Title.toUpperCase();
		}


		System.out.println("profile Name" + profileMap.get("Name"));

		System.out.println("Client ID" + profileMap.get("ClientID"));

		try {

			// Navigating to Client Relations
			click("Profile.OperaCloudMenu_ClientRelations", 100, "clickable");

			// Navigating to Profiles
			click("Profile.OperaCloudMenu_ClientRelations_Profiles", 100, "clickable");

			// Navigating to Manage Profile
			click("Profile.OperaCloudMenu_ClientRelations_Profiles_ManageProfile", 100, "clickable");

			//Checking the presence of Manage profile page
			waitForSpinnerToDisappear(10);


			if(Utils.isExists("Profile.SearchBasicLink")) {
				Utils.element("Profile.SearchBasicLink").click();
			}

			Utils.textBox("Profile.manage_profile_basicSearch_txt", profileMap.get("ClientID"));
			Utils.tabKey("Profile.manage_profile_basicSearch_txt");


			click("Profile.manage_profile_basicSearch_searchBtn",10,"clickable");
			waitForSpinnerToDisappear(10);

			//Checking if the table returns any data
			List<WebElement>  rows = Utils.elements("Profile.TableGrid"); 
			if(rows.size()>0) {
				driver.findElement(By.xpath("//a/span[contains(.,'"+name+"') and contains(.,'"+FirstName+"') and contains(.,'"+newT+"')]")).click();
			}
			else {
				logger.log(LogStatus.FAIL,"Profile is not shown on the manage profile screen :");
				tearDown();
			}

			waitForSpinnerToDisappear(10);
			//Validate ClientID 			
			ClientID=Utils.getAttributeOfElement("Profile.manage_profile_nameID", "data-ocformvalue", 60, "presence");
			if (!ClientID.equals("")) {
				System.out.println("Client ID created successfully :"+ClientID);
				logger.log(LogStatus.PASS,"Client ID created successfully :"+ClientID);
			} else {
				System.out.println("Client ID not created successfully :"+ClientID);
				logger.log(LogStatus.FAIL,"Client ID not created successfully :"+ClientID);
				tearDown();
			}


			// Validating profile name
			String profilename="";
			List flag = driver.findElements(By.xpath("//a/span[contains(.,'"+name+"') and contains(.,'"+FirstName+"') and contains(.,'"+newT+"')]")); 
			System.out.println(driver.findElement(By.xpath("//a/span[contains(.,'"+name+"') and contains(.,'"+FirstName+"') and contains(.,'"+newT+"')]")).getText());
			if(flag.size()>0) {
				profilename = driver.findElement(By.xpath("//a/span[contains(.,'"+name+"') and contains(.,'"+FirstName+"') and contains(.,'"+newT+"')]")).getText();
				logger.log(LogStatus.PASS,"Profile name is validated successfully :"+ profilename);
				System.out.println("profile name is validated");
			}
			else {
				logger.log(LogStatus.FAIL,"Profile name is not validated successfully :"+ profilename);
			}

			// Validate Communication Value / Phone No
			if (getText("Profile.label.ManageProfiles_HomeNumber").equals(profileMap.get("CommunicationValue"))) {
				System.out.println("Phone No created and validated successsfully :"+profileMap.get("CommunicationValue"));
				logger.log(LogStatus.PASS,"Phone No validated successsfully :"+profileMap.get("CommunicationValue"));
			} else {
				System.out.println("Phone No is not created successsfully :"+profileMap.get("CommunicationValue"));
				logger.log(LogStatus.FAIL,"Phone No is not validated successsfully :"+profileMap.get("CommunicationValue"));
			}


		} catch (Exception e) {
			Utils.takeScreenshot(driver, testClassName);
			logger.log(LogStatus.FAIL, "Profile Super Search not done :: Failed " + e.getMessage());
			throw (e);
		}
	}

}