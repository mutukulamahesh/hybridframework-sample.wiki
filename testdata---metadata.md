D:\qaautomation\ui\testdata\metadata

D:\qaautomation\ui\testdata\metadata\dataBank
**EnvironmentDetails.xlsx**

Sheet:Configuration

KEY	VAB
RunMode	YES
Browser	Chrome
Env	Automation
URL	https://nplvabcloud18ssd.us.oracle.com/OPERA9/o90_smoke12c/operacloud?TPOCID=Y
Email	YES
HUB	DFLT_FIRST
Property	SK003
UserName	auto.sfirst
Password	Welcome123
CashierId	3
weblogic_url	http://cloudsmoke12cws1.us.oracle.com:7021/console/
weblogic_username	weblogic
weblogic_password	opera321
osb_url	http://cloudsmoke12csb1.us.oracle.com:7031/servicebus/faces/login
osb_username	weblogic
osb_password	opera321


Sheet: RunConfig

KEY	VALUE
RunMode	YES
Set	LPAD


**************************************************************************************************************************

D:\qaautomation\ui\testdata\metadata\objectrepo

D:\qaautomation\ui\testdata\metadata\objectrepo\crm

**Profile.properties**

#Main Menu
Profile.MainMenu = xpath&//img[@title="Show Menu"]
Profile.OperaCloudMenu = xpath&//*[@data-ocid="LINK_OPERACLOUD"]
Profile.OperaCloudMenu_ClientRelations = xpath&//*[text()='Client Relations']
Profile.OperaCloudMenu_ClientRelations_Profiles = xpath&//tr[@data-ocid="MENU_ODEC_DRPMN_MB_MN_SI"]/following::td[text()='Profiles']
Profile.OperaCloudMenu_ClientRelations_Profiles_ManageProfile = xpath&//*[text()='Manage Profile']

#Profiles
Profile.link_ManageProfiles_IWantTo=xpath&//*[@data-ocid="ODE_BSCRN_HDR_PNL"]/div/table/tbody/tr/td[5]/span/span/span[2]/a
Profile.link_ManageProfiles_SourceProfile=xpath&//*[@data-ocid="LINK_SOURCEPROFILE"]
Profile.txt_ManageProfiles_Name=xpath&//*[@data-ocid="TXT_CNTNT_NAME"]
Profile.txt_ManageProfiles_Type=xpath&//*[@data-ocid="0_TXT_CNTNT_COMMUNICATIONTYPE"]
Profile.txt_ManageProfiles_CommunicationValue=xpath&//*[@data-ocid="0_TXT_CNTNT_COMMUNICATIONVALUE"]
Profile.txt_ManageProfiles_AddressType=xpath&//*[@data-ocid="TXT_CNTNT_ADDRESSTYPE"]

*************************************************************************************************************************

D:\qaautomation\ui\testdata\metadata\objectrepo\rsv
**Reservation.properties**

#Reservations
#Menu
Reservation.booking_menu = link&Bookings
Reservation.reservation_menu = xpath&//td[text()='Reservations']
Reservation.manage_reservation = xpath&//*[@data-ocid="MITEM_MANAGERESERVATION"]//td[text()='Manage Reservation']
Reservation.LookToBook_Menu = xpath&//*[@data-ocid="MITEM_LOOKTOBOOKSALESSCREEN"] 

#New reservation Elements
Reservation.manage_reservation_validationtxt = xpath&//h1[contains(.,'Manage Reservation')]
Reservation.manage_reservation_IWantto = xpath&//a[contains(.,'I Want To')]/img
Reservation.create_new_resn = xpath&//a[@data-ocid="LINK_RESERVATION"]/span|//span[text()='Reservation']
Reservation.New_Reservation_Button=xpath&//*[@data-ocid="BTN_LNK_NEWRESERVATION"]



