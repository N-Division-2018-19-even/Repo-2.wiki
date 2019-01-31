# Need statement : "In cargo warehouse there is a need of sorting different packages based on shape and color. The warehouse manager is willing to automate this process."
### Designers : Nikita Naik, Mithun Chavan, Sanobar Mateen R Morab, Shivanand Sannappannavar
### Clients : Sir Sanjeev Kavale
### Users : Illiterate laborers


**QUESTION**|**ANSWER**|**CATEGORY**
-|-|-
1.How will the machine be used?|To sort the packages in warehouse.|Objective
2.Who will use it?|Illiterate laborers.|Objective
3.What other features are you expecting in the machine?|It should be user-friendly and quick|Objective
4.What is the maximum load of objects to be sorted?|They will be light-weight things.|Objective
5.On what basis do you want the packages to be sorted?|They must be sorted based on color,shape and size.|Objective
6.Anything else that you want to add regarding the sorter?|It would be convenient if the machine could provide me with count of each sorted object.|Objective  
7.How much do you expect the cost of machine to be?|Less than Rs.4000 |Constraint
8.What should be the size of machine for the application at your warehouse?|1.5 ft x 1.5 ft x 1.5 ft|Constraint
9.Is there any specific color you wish to be considered for sorting?|Yes, objects should be sorted based green and black color only.|Constraint
10.What will be the shapes that will be sorted in the machine?|Tennis balls, T T balls, Cubes(4 cm x 4 cm x 4 cm)|Constraint
11.Do you want the machine to work manually or automatic?|Automatic|Function
12.Whether the machine should be fixed or movable?|Fixed at one place|Function
13.What will be the working hours of the machine?|It shall work continuously.|Function
14.How should the objects be passed to the sorting machine?|The objects will be moved over a conveyor belt and sorted out at the end.|Function

### Following was the information obtained through basic research and customer interaction
**OBSERVATION AND LITERARY SURVEY**|**REQUIREMENTS**
-|-
1.Based on size of machine.|Dimensions(feet) 1.5 x 1.5 x 1.5
2.Based on cost of sorter.|Less than Rs.4000
3.Based on features of other competing products.|Machine should sort quickly.
4.Based on the features expected by the client.|Machine should provide count of every sorted object
5.Notification about task completion is to be given.|Simple indicator should be used

### 1.1 List of design objectives

a)Machine must be user-friendly. (No much human interaction or complications should be involved)

b)Machine should sort, in as much as less time possible.

c)Machine should sort given objects based on color, shape and size.

d)Machine should be accurate in sorting.

### 1.2 Prioritize identified design objectives

Clients Objectives
 
Sl no.|Objectives
-|-
1.|Sort Objects
2.|Sort Quickly
3.|Easy to use
4.|Accuracy 

### Pairwise Comparison Chart

**Goals**|**Sort objects**|**Sort quickly**|**Easy to use**|**Accuracy**|**Score**
-|-|-|-|-|-
Sort Objects|****|1|0|1|2
Sort Quickly|0|****|0|0|0
Easy to use|1|1|****|1|3
Accuracy|0|1|0|****|1

**Rank of objectives**

RANK|OBJECTIVES
-|-
1.|Easy to use
2.|Sort Objects
3.|Accuracy in sorting
4.|Sort Quickly

### Problem definition version 1.1
"Design a sorting machine; which is easy to use, sorts the objects based on shape, color and size. It should be accurate and quick at sorting. The process should be automated."

### 1.2 Identify the constraints
1. Cost of machine should not exceed Rs. 4000.
2. Dimensions of machine should be less than 1.5 ft x 1.5 ft x 1.5 ft
3. Machine should sort objects of green and black color only. 
4. Machine should sort tennis balls, T.T balls and cubes only(based on shape).

### Problem definition version 1.2
"Design a sorting machine; which is easy to use, sorts the objects based on shape, color and size. It should be accurate and quick at sorting. The process should be automated. Cost of machine should not exceed Rs. 4000, also its dimensions should not go beyond 1.5 ft x 1.5 ft x 1.5 ft. It should sort tennis balls, T.T balls and cubes(of dimensions(cm) 4 x 4 x 4) and the colors considered for sorting should be green and black only."

### 1.3 Establish Functions
1) Sort objects based on mentioned constraints by employing the medium of conveyor belt.
2) Provide the count of each sorted object.
3) Notify about task completion.

### Problem definition version 1.3
"Design a sorting machine; which is easy to use, sorts the objects based on shape, color and size. It should be accurate and quick at sorting. The process should be automated. Cost of machine should not exceed Rs. 4000, its dimensions should not go beyond 1.5 ft x 1.5 ft x 1.5 ft. It should sort tennis balls, T.T balls and cubes(of dimensions(cm) 4 x 4 x 4) and the colors considered for sorting should be green and black only. Things to be sorted must be sent via a conveyor belt. The sorter should provide with the count of each type of sorted object and also notify about the task completion."