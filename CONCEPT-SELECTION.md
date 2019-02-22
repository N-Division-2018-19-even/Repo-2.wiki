## Weight-age assigned to prioritized objectives 
Objectives|Weight-age
-|-
Simplicity in machine|8
Sort accurately|7
Easy to Use|6
Sort Quickly|4

### PUGH Chart
Objectives|Weight-age|Design Idea 1|Design Idea 2|Design Idea 3|Design Idea 4
-|-|-|-|-|-
Simplicity in machine|8|datum|+|-|+|
Sort accurately|7|datum|+|+|-|
Easy to Use|6|datum|-|0|+|
Sort Quickly|4|datum|-|-|+|
+Score||0|15|7|18
-Score||0|-10|-12|-7
Total||0|5|-5|11

### _The best concept selected is 'Design Idea 4'._

***

## Justification:

Design Idea No.|Objectives|Score given|Justification|
-|-|-|-|
1.|Simplicity in machine|0|datum|
| |Sort accurately|0|datum|
| |Easy to use|0|datum|
| |Sort quickly|0|datum|

***

Design Idea No.|Objectives|Score given|Justification|
-|-|-|-|
2.|Simplicity in machine|+8|The machine design 2 does not involve as much complexity as design 1(datum) involves, because of absence of flapping gates( These would require lot of controlling mechanisms.) which are prevalent in the latter. 
| |Sort accurately|+7|Since the design involves use of image processing techniques to detect shape, size and color; the chances of improper detection are very low.
| |Easy to use|-6|The user will have many containers(6) around the setup, hence collecting all the sorted materials becomes a bit tedious. 
| |Sort quickly|-4|As datum mainly involves gravitational principles for movement of objects, it is more quick at sorting than this design.

***

Design Idea No.|Objectives|Score given|Justification|
-|-|-|-|
3.|Simplicity in machine|-8|Design 3 requires conveyor belts as well as roller belts which add to the complexity of machine working and mechanism. Building the components and assembling becomes a tedious process. 
| |Sort accurately|+7|The mechanisms involved are precise enough to provide the required accuracy. It is more accurate than design 1 because it does not work on gravitational assistance and thus maintains lesser inaccuracy.
| |Easy to use|0| Both designs involve same extent of human intervention and thus given 0 score. 
| |Sort quickly|-4|Since this design involves more use of conveyor and roller belts, besides mechanical method of segregation makes it slower at the task.

***

Design Idea No.|Objectives|Score given|Justification|
-|-|-|-
4.|Simplicity in machine|+8|This design involves less use of components. Thus making easy to handle, manufacture and use.|
| |Sort accurately|-7|The disk used to store sorted objects may gain more torque and end up in wrong position thus, there is probability of inaccuracy
| |Easy to use|+6|The user will find collection of objects quiet easier than what other designs involve. It is because of a single storage unit with six compartments, making collection of sorted materials easier.
| |Sort quickly|+4|It uses image processing for detection, conveyor belt for movement and disk to store which rotates automatically on sensing all parameters. Therefore it is quick, as it avoids any intermediate steps from sorting to dispensing.  


## Clustering of sub-function and functions in to sub system in glass box.

![](https://user-images.githubusercontent.com/47204757/53216809-cd045000-367b-11e9-9c81-babe34fff359.png)

## Identified list of Subsystems:
  1)Storing Unit

  2)Sorting Unit

  3)Dispensing Unit

## FUNCTIONAL TREE Vs COMPONENT HIERARCHY:

![function n component hierarchy](https://user-images.githubusercontent.com/46932755/53194120-7e957980-35c7-11e9-91e8-82ecf890ea5e.png)


## SYSTEM INTERACTION AND DETAILS TABLE(for all subsystems)

***

### SUB SYSTEM 1 :

INTERACTIONS|SUB SYSTEM 2| SUB SYSTEM 3
-|-|-
Material Interaction|1|0
Energy Interaction|0|0
Data Interaction|1|0
Spatial Interaction|1|0

#### Description :
**Subsystem 1 and 2 :**

Data interaction : Signals will flow so that only one object comes at a time to the subsystem 2.

Material interaction : Unsorted objects will flow from subsystem 1 to subsystem 2.

Spatial Interaction : Since the materials need to flow from  subsystem 1 to subsystem 2, both the systems should be attached.

***

### SUB SYSTEM 2 :
INTERACTIONS|SUB SYSTEM 1| SUB SYSTEM 3
-|-|-
Material Interaction|1|1
Energy Interaction|0|0
Data Interaction|1|1
Spatial Interaction|1|1

#### Description: 

**Subsystem 2 and 1 :** 

Data interaction : Data signals will flow so that only one object comes at a time to the subsystem 2.

Material interaction : Unsorted objects will flow from subsystem 1 to subsystem 2.

Spatial interaction : These systems are going to be connected in order to pass objects from storage spot to main sorting unit.

**Subsystem 2 and 3 :**

Data interaction : Data signals will flow from subsystem 2 to subsystem 3 to notify the user once the work is completed. Also the count of every sorted material is provided to subsystem 3 by the subsystem 2. 

Material interaction : Sorted materials will move from subsystem 2 to subsystem 3 and get stored in their respective containers.

Spatial Interaction : Since the materials need to flow from  subsystem 2 to subsystem 3, both the systems will be attached.


***

### SUB SYSTEM 3 :

INTERACTIONS|SUB SYSTEM 1| SUB SYSTEM 2
-|-|-
Material Interaction|0|1
Energy Interaction|0|0
Data Interaction|0|1
Spatial Interaction|0|1

#### Description :

**Subsystem 2 and 3 :**

Data interaction : Data signals will flow from subsystem 2 to subsystem 3 to notify the user once the work is completed. Also the count of every sorted material is provided to subsystem 3 by the subsystem 2. 

Material interaction : Sorted materials will move from subsystem 2 to subsystem 3 and get stored in their respective containers.

Spatial Interaction : Since the materials need to flow from  subsystem 2 to subsystem 3, both the systems will be attached.The sorted objects will enter the sub system 3 for the further notification and counting. 



