### Sprint 2 testing phase 

FUNCTIONS|PLANNED INPUTS FOR THE FUNCTION|TEST PROCEDURE FOR CHECKING FUNCTION| EXPECTED OUTPUTS FOR THE FUNCTION|ACTUAL OUTPUTS AFTER TESTING | PASS/FAIL 
-|-|-|-|-|-|
1|Code of dc motor and power supply through 12 V adapter,Objects|Code was uploaded and power supply was given| The objects should be move on the conveyor.|Objects gradually move.|PASS
2|Code of both subsystems and power supply, Objects|objects are put in first container and adapter is turned on.|Objects should come from subsystem 1 and fall onto conveyor. From here they move over conveyor and fall.|The objects came on conveyor one by one and moved from there to next subsystem.|PASS
3|Code for color detection was uploaded in arduino 2.|Both arduino are connected to each other and few objects are dumped in first container. To check Arduino connectivity the value obtained from arduino 2 is printed in serial monitor.|Conveyor should stop moving when object detected by IR sensor and Matlab code should start executing. Serial monitor reading should vary with varying color and be displayed on Serial monitor.|The code worked properly for color detection and corresponding values(0 or 1) were displayed on Serial monitor.|PASS

**SUMMARY :**

Subsystem two consists of a conveyor belt, a 10 rpm DC motor, 4 L-shaped rods,2 IR sensors and a Webcam. First of all we checked the working of DC Motor, IR sensor, and the webcam individually and then after building the sprint 2, everything was integrated.After testing, the dc motor runs accurately and rotates the conveyor. The IR sensor under the webcam would sense the object and stop the rotation of DC motor. The webcam would take snapshots as soon as the object comes under it and the conveyor stops. Further after sensing the colors and   execution of the Matlab code the conveyor will start rotating again.The Functions were carried out properly as planned. The plan thought for it is as follows: When the object is placed on the conveyor , first IR sensor should sense the object and stop the rotation of dc motor from sprint 1 so that it avoids rushing of objects one after the other. Further the conveyor belt should move and the object should come under the web cam. The DC motor in the sprint 1 moves and sends the object one by one accurately and further the process is carried out properly as planned. The IR sensor helped in stopping the rotation of DC motor and thus tasks were carried out smoothly. Both the sprints worked accordingly as programmed





