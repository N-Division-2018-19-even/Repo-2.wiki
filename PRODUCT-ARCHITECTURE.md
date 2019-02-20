
## Identified Sub Systems List: 

Sl.No|Sub System Name
-|-
1|Storing and placing
2|Sorting
3|Control Unit


### SUB SYSTEM 1:
INTERACTIONS|SUB SYSTEM 2| SUB SYSTEM 3
-|-|-
Energy Interaction|0|0
Data Interaction|1|0
Material Interaction|1|0
Spatial Interaction|1|0

#### Description:
**Subsystem 1 and 2 :**

Data interaction : Data signals will flow so that only one object comes at a time to the subsystem 2.

Material interaction : Unsorted objects will flow from subsystem 1 to subsystem 2.
+
Spatial Interaction : Since the materials need to flow from  subsystem 1 to subsystem 2, both the systems should be attached.

### SUB SYSTEM 2 :
INTERACTIONS|SUB SYSTEM 1| SUB SYSTEM 3
-|-|-
Energy Interaction|0|0
Data Interaction|1|1
Material Interaction|1|1
Spatial Interaction|1|1

Description: 

**Subsystem 2 and 1** 

Data interaction : Data signals will flow so that only one object comes at a time to the subsystem 2.

Material interaction : Unsorted objects will flow from subsystem 1 to subsystem 2.

Spatial interaction : These systems are going to be connected in order to pass objects from storage spot to main sorting unit.

**Subsystem 2 and 3**

Data interaction : Data signals will flow from subsystem 2 to subsystem 3 to notify the user once the work is completed.

Material interaction : Materials will flow from subsystem 2 to subsystem 3 for notification purpose.

Spatial Interaction : Since the materials need to flow from  subsystem 2 to subsystem 3, both the systems will be attached.The sorted objects will enter the sub system 3 for the further notification and counting.


### SUB SYSTEM 3:

INTERACTIONS|SUB SYSTEM 1| SUB SYSTEM 2
-|-|-
Energy Interaction|0|0
Data Interaction|0|1
Material Interaction|0|1
Spatial Interaction|0|1

**Subsystem 2 and 3 :**

Data interaction : Data signals will flow from subsystem 2 to subsystem 3 to notify the user once the work is completed.

Material interaction : Materials will flow from subsystem 2 to subsystem 3 for notification purpose.

Spatial Interaction : Since the materials need to flow from  subsystem 2 to subsystem 3, both the systems will be attached.The sorted objects will enter the sub system 3 for the further notification and counting.