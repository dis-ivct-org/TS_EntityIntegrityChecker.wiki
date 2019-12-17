# Documentation for TS_EntityIntegrityChecker (RPR2 / NETN)
This test suite is used to verify that a System Under Test (SUT) is publishing Real-Time Platform Reference version 2 (RPR2) Federation Object Model (FOM) entities that comply with a given Conformance Statement (CS). In particular, the test looks at the EntityIdentifier, EntityType, and Spatial attributes.

For this test suite, the conformance statement is a comma separated values (CSV) text file.

# Package Contents
The different folders contained in this project refer to different capabilities and features. Refer to this section for a description of each.

## EntityAgent
Contains the SiSuT project. The list of published entities comes from a .csv file referred in src/main/resources/config/config.properties. This project contains dependencies to the models-encoders project.

## RuntimeConfig
The folder RuntimeConfig contains the required configuration to run the testcases using the IVCT test runner. "Installing" the capabilities of this TestSuite is done by compiling and building the project and copying the resulting compiled files to the IVCT_Framework RuntimeConfig folder. The copied tests then become available for startup through the TestEngine when the proper configuration files (as .json) are also copied to the RuntimeConfig.
More information on this subject can be found in the wiki (https://github.com/MSG134/IVCT_Runtime/wiki)

## TS_EntityIntegrityChecker
This project contains the main testing logic. This project contains dependencies to the models-encoders and msg134-ivct-framework projects.