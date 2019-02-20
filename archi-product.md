# PRODUCT ARCHITECTURE 

##Identified Sub Systems List: 

Sl.No|Sub System Name
-|-
1|Storing and placing
2|Sorting
3|Notifying


### SUB SYSTEM 1:
INTERACTIONS|SUB SYSTEM 2| SUB SYSTEM 3
-|-|-
Energy Interaction||0
Data Interaction|1|0
Material Interaction|1|0
Spatial Interaction|1|0

#### Description:
 Data interaction of subsystem 1 with respect to sub system 2: Data signals will flow so that only one object comes at a time to the subsystem 2.
Material interaction of subsystem 1 with respect to sub system 2: Materials will flow from subsystem 1 to subsystem 2.
Spatial Interaction of subsystem 1 with respect to sub system 2: Since the materials need to flow from  subsystem 1 to subsystem 2, both the systems should be attached.


### SUB SYSTEM 2 :
INTERACTIONS|SUB SYSTEM 1| SUB SYSTEM 3
-|-|-
Energy Interaction||
Data Interaction|1|1
Material Interaction|1|1
Spatial Interaction|1|1

Description: 



### SUB SYSTEM 3:
INTERACTIONS|SUB SYSTEM 1| SUB SYSTEM 2
-|-|-
Energy Interaction|0|0
Data Interaction|0|1
Material Interaction|0|1
Spatial Interaction|0|1


1} Data interaction of subsystem 3 with respect to sub system 2: Data signals will flow from subsystem 2 to subsystem 3 to notify the user once the work is completed.
2} Material interaction of subsystem 3 with respect to sub system 2: Materials will flow from subsystem 2 to subsystem 3 for notification purpose.
3} Spatial Interaction of subsystem 3 with respect to sub system 2: Since the materials need to flow from  subsystem 2 to subsystem 3, both the systems will be attached.The sorted objects will enter the sub system 3 for the further notification and counting.























