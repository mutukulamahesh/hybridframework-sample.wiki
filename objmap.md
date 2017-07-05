#Application Specific
#objectmap.properties
URL=http://hkl104300.hk.hsbc/carm-di/resources/html/LandingPage.html
URL_QA=https://hkl103734.hk.hsbc:31000/carm-di/resources/html/LandingPage.html
Env=qa

IE = Drivers\\IEDriverServer.exe
Chrome = Drivers\\chromedriver.exe
Path_TestData = testData\\
File_TestData = TestData.xlsx
result_TestData = result.xlsx

title=CARM FSA

#Login Page Elements

username = xpath:.//*[@id='userId']
password = xpath:.//*[@id='inputPassword']
signin = xpath:.//*[@id='btnLogin']
signout= xpath:.//*[@id='logoffCarm']/img

languageSelect=xpath:.//*[@id='languageControl']
siteId = xpath:.//*[@id='siteId']

#Home Page Elements

homepage = xpath:.//*[@id='nav-home']/a
homepage_id = id:nav-home
homepage_validation = xpath:html/body/div[2]/div/div/div[3]/div[1]/div/div
