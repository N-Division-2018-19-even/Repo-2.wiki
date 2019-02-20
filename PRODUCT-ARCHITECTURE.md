
## Identified Sub Systems List: 

Sl. No|Sub System Name
-|-
1|Storing and Placing Unit
2|Sorting Unit
3|Dispensing Unit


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