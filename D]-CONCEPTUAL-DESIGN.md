
Problem definition:

"Design a sorting machine; which is easy to use, sorts the objects based on shape, color and size. It should be accurate and quick at sorting. The process should be automated. Cost of machine should not exceed Rs. 4000, its dimensions should not go beyond 1.5 ft x 1.5 ft x 1.5 ft. It should sort tennis balls, T.T balls and cubes(of dimensions(cm) 4 x 4 x 4) and the colors considered for sorting should be green and black only. The sorter should provide with the count of each type of sorted object and also notify about the task completion."

### Inputs and outputs for the system
INPUT|OUTPUT
-|-
Electrical energy|Heat
Unsorted objects(T.T. balls, tennis balls and cubes)|Sorted objects
Data|Count of sorted objects, Notification 

### BLACK BOX REPRESENTATION

![](https://user-images.githubusercontent.com/47204757/52529109-1d8dbc00-2d12-11e9-9556-40dcf79a042b.jpg)

### Main Functions of the system
1) Placing
2) Sorting
3) Notifying

### User-interaction and system behavior

### PLACING
USER-INTERACTION|SYSTEM BEHAVIOR
-|-
Switch the machine on.|Check weather the container that store unsorted objects is empty.
_|Ask user to dump all the objects which are to be sorted.
Provide the machine, with objects to be sorted.|Accept the objects .
_|Store the objects and then place it one by one.
### SORTING
USER-INTERACTION|SYSTEM BEHAVIOR
-|-
Give command to 'begin with sorting'.|Accept the command.
_|Begin sorting process.
_|Accept the objects one-by-one.
_|Recognize color of objects.
_|Sense shape of objects. 
_|Recognize size of object.
_|Put the objects in respective containers based on their shape, size and color.
_|Store sorted objects.

### NOTIFYING

USER-INTERACTION|SYSTEM BEHAVIOR
-|-
_|Notify about task completion.
_|Display count of all the various objects
Accept the sorted objects along with count.|Ask if user wants to continue with another round of segregation or stop and exit.
Enter choice|Based on users choice either, begin with the above process again or power off the sorter.

### FUNTIONAL TREE:- 

![picture1](https://user-images.githubusercontent.com/46932755/52656296-e1419380-2eaa-11e9-9c02-346660140693.png)

### GLASS BOX:-

![picture2](https://user-images.githubusercontent.com/46932755/52662411-fcb39b00-2eb8-11e9-8973-f59d9d323b1d.png)

### Morphological Chart
![morphological chart](https://user-images.githubusercontent.com/46932755/52697174-c06a5400-2f25-11e9-9a31-d4a4bc966bc3.png)

### CONCEPTUAL DESIGNS:
**DESIGN 1 :**

![img_20190213_115453](https://user-images.githubusercontent.com/46932755/52692082-c2c5b180-2f17-11e9-8a96-841127998631.jpg)

**DESIGN 2 :** 

![](https://user-images.githubusercontent.com/47204757/52693921-24286780-2f8e-11e9-8c27-a9ba2683fadf.jpg)

**DESIGN 3 :** 

![](https://user-images.githubusercontent.com/47204757/53216094-6d0caa00-3679-11e9-884a-1f83023ad04f.jpg)

**DESIGN 4 :** 
![model](https://user-images.githubusercontent.com/46932755/57328167-4fa29480-712e-11e9-9ae0-46845dec9641.png)


