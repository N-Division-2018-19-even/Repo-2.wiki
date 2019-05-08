 ### Functionality test report:

FUNCTIONS|PLANNED INPUTS FOR THE FUNCTION|TEST PROCEDURE FOR CHECKING FUNCTION| EXPECTED OUTPUTS FOR THE FUNCTION|ACTUAL OUTPUTS AFTER TESTING | PASS/FAIL 
-|-|-|-|-|-|
1|Code of servo and power supply through 5 V adapter|Code was uploaded and power supply was given| The servo should rotate as per uploaded program.|Servo rotates properly.|PASS|
2|Code,power| Angles are varied to know correct positioning of dispenser|Code is uploaded and verified till proper angles for servo are known.|Accurate results were obtained|PASS|
3|Code of entire system, power supply, objects to be sorted|Power supply is given and objects of different color are given|The objects should be sorted according to their color with minimum accuracy of 80%|Accuracy obtained is ranging from 82 - 90%|PASS

**SUMMARY :**
1. The following subsystem consists of a servo motor and a container. Testing of the servo motor was done prior to the making of sprint 3.An external supply of 5 V and 2 A was given to it.The servo motor moved according to the commands given by the arduino. Functionality Test results were accurate.
2. The plan thought behind this sprint is as follows, when the object is processed by the Matlab, a signal is sent to the arduino. The arduino would again be responsible for the rotation of the servo motor in specified angles.The servo moves exactly according to the given commands. The whole model worked properly even after the integration. Our functionality plans worked as we wished it to. Integration test results were properly executed.