The test validates the integrity of Base Entities instances published by the System under Test (SuT). The information validated is based on a shared pre-defined scenario between both the IVCT_TestRunner and the SuT. The currently in use scenario describes multiple base entities taken from the GRIM-RPR standard which are then loaded through a csv file.

The TestSuite is divided in three different element verifications but in a single testcase. Each test case follows the same workflow but validates different element of an Entity. The elements that will be validated in those TestCases are the EntityIdentifier, the EntityType and the initial Spatial attribute.

The TestCase flow is as follows: 

The SuT needs to connect to the federation and publish every entity in the scenario document through PDUs. The SuT must also be able to reflect EntityIdentifier, EntityType and Spatial attribute requests. The TS will then collect these incoming PDUs through the DisManager class and translate these into Java objects. An integrity check is then performed between the expected objects (given through a .csv) and the collected ones from PDUs.

Spatial attributes depend on the type of the dead reckoning algorithm chosen. The spatial attributes have been implemented only for the most used algorithms DRM_FPW and DRM_RVW.