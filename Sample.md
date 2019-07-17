qaautomation
 1-- build 
    i--> uibuilds
       A)--> config.properties
             rootPath=D:\GitRepo\OPERACloud\qaautomation
       B)--> CRMUIAuto
             For /F "tokens=1* delims==" %%A IN (config.properties) DO (
    IF "%%A"=="rootPath" set projectRootRepositoryInRunningMachine=%%B
)
set projectLocation=%projectRootRepositoryInRunningMachine%\ui\auto\CRMUIAuto

cd %projectLocation%

call mvn clean

call mvn install -f %projectLocation%\pom.xml -DskipTests

call copy /Y %projectLocation%\target\CRMUIAuto-0.0.1-SNAPSHOT-jar-with-dependencies.jar  %projectRootRepositoryInRunningMachine%\catalog\uiautosuites\CRMUIAuto\CRMUIAuto-0.0.1-SNAPSHOT-jar-with-dependencies.jar

call echo D | xcopy /Y /I %projectRootRepositoryInRunningMachine%\ui\testdata\metadata\objectrepo\crm %projectRootRepositoryInRunningMachine%\catalog\testdata\metadata\objectrepo\crm /E

call echo D | xcopy /Y /I %projectRootRepositoryInRunningMachine%\ui\testdata\crm  %projectRootRepositoryInRunningMachine%\catalog\testdata\crm /E

           C) --> OPERACloudUIQAA
                 For /F "tokens=1* delims==" %%A IN (config.properties) DO (
    IF "%%A"=="rootPath" set projectRootRepositoryInRunningMachine=%%B
)
set projectLocation=%projectRootRepositoryInRunningMachine%\build\uibuilds
cd %projectLocation%
call OPERAFWUILib.bat

set projectLocation=%projectRootRepositoryInRunningMachine%\build\uibuilds
cd %projectLocation%
call OPERAUIConfig.bat

set projectLocation=%projectRootRepositoryInRunningMachine%\build\uibuilds
cd %projectLocation%
call OPERAUIGeneric.bat

set projectLocation=%projectRootRepositoryInRunningMachine%\build\uibuilds
cd %projectLocation%
call CRMUIAuto.bat

set projectLocation=%projectRootRepositoryInRunningMachine%\build\uibuilds
cd %projectLocation%
call RSVUIAuto.bat

set projectLocation=%projectRootRepositoryInRunningMachine%\build\uibuilds
cd %projectLocation%
call PARUIAuto.bat

set projectLocation=%projectRootRepositoryInRunningMachine%\build\uibuilds
cd %projectLocation%
call FOFUIAuto.bat

set projectLocation=%projectRootRepositoryInRunningMachine%\build\uibuilds
cd %projectLocation%
call EVMUIAuto.bat

set projectLocation=%projectRootRepositoryInRunningMachine%\build\uibuilds
cd %projectLocation%
call OPERAUIAuto.bat
              
2-- catalog
   i --> generic
       A) driver
   ii --> testdata
       A) crm
       B) metadata
   iii --> uiautosuites
3-- common
   i --> libraries
   ii -->CustomExtentReports
4-- ui
    i --> auto
         A) CRMUIAUTO
         B) OPERAUIAuto
    ii --> generic
          A) driver
          B) OperaAFWUILib
    iii --> testdata
          A) CRM --> profile --> databank --> profile.xlsx
          B) metadata 
             --> dataBank -->EnvironmentDetail.xlsx
             --> objectrepo -->crm -->Profile.properties
          C) config.properties
          D) ExecutionTime.properties

