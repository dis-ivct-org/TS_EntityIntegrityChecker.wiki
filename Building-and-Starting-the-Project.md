# How to Build

First, follow the instructions to install the [IVCT Framework](https://github.com/dis-ivct-org/IVCT_Framework) if it is not already done. Make sure the compiled files are present on the local m2 repository as this project is dependent on them. It might be necessary to modify the files from IVCT_Framework in order to properly link the 

In the IVCT_Framework folder:
gradlew clean
gradlew build  
gradlew install 

The same steps then need to be performed for the Models & Encoders project, available at https://github.com/dis-ivct-org/Models-Encoders

Make sure your gradle file points to the correct path for open-dis libraries in TS_EntityIntegrityChecker/TS_DisBaseEntityIntegrityChecker/TS_DisBaseEntityIntegrityChecker.gradle and TS_EntityIntegrityChecker/DisEntitySut/DisEntitySut.gradle :

compile files ("\\YOUR_PATH_HERE\\openDis\\open-dis_4.16.jar")
compile files ("\\YOUR_PATH_HERE\\openDis\\dis-enums_1.1.jar")

You can then build the TestSuite itself, as the necessary dependencies are now installed. In the TestSuite folder:
gradlew build
gradlew install

 - It is important to copy and paste the TS/IVCT_Runtime contents to the IVCT_Framework/RuntimeConfig folder without overwriting.
 - TS\_EntityIntegrityChecker/build/install/TS\_EntityIntegrityChecker/ folder needs to be copied into IVCT\_Framework\_RuntimeConfig/TestSuites/
 - Then set the rtiHostName in IVCT’s RuntimeConfig/EntityAgent/TS_EntityIntegrityChecker/TcParam.json
 - If you are using the SiSuT (Agent), then its RuntimeConfig/IVCTsut/WeaponFireAgent/resources/config/config.properties must be set with proper values.

The badge and the SuT information should have been copied from the TestSuite to the IVCT_Framework'S RuntimeConfig.
The SuT and the IVCTtest use the same scenario document and are both connected to the same federation. The SuT has the capability to create the entities as requested in the .csv scenario.

The environment variable IVCT\_CONF must point to the RuntimeConfig folder.



At this point, everything should now be ready to be started from the UI project communicating with the TC.exec project.
