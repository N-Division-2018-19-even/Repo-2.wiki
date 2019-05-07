# Need statement : "In cargo warehouse there is a need of sorting different packages based on shape and color. The warehouse manager is willing to automate this process."
### Designers : Nikita Naik, Sanobar Mateen R Morab, Shivanand Sannappannavar, Mithun Chavan
### Clients : Sir Sanjeev Kavale
### Users : Illiterate laborers

## Interaction with the client.
**QUESTION**|**ANSWER**|**CATEGORY**
-|-|-
1.How will the machine be used?|Sort the given objects.|Objective
2.On what basis do you want the packages to be sorted?|Basis of sorting should be on color,shape and size.|Objective
3.Who will use it?|Since Illiterate laborers are going to use, it should be easy to use. |Objective
4.What is the maximum load of objects to be sorted?|The machine can sort objects of light-weight.|Objective
5.Do you want the machine to work manually or automatic?|As much as possible human intervention is to be avoided. Thus machine shall be automatic or semi-automatic.|Objective
6.How much do you expect the cost of machine to be?|Less than Rs.4000 |Constraint
7.What should be the maximum number of objects to be sorted in one operational cycle?|Maximum of 30 objects will be given to the machine as an input.|Constraint
8.What should be the size of machine for the application at your warehouse?|1.5 ft x 1.5 ft x 1.5 ft|Constraint
9.Is there any specific color you wish to be considered for sorting?|Yes, objects should be sorted on based green and black color only.|Constraint
10.Will there be any particular shapes that will be sorted in the machine?|Client requires sorting of tennis balls, T.T. balls and cubes(4 cm x 4 cm x 4 cm) only.|Constraint
11.Whether the machine should be fixed or movable?|Fixed at one place|Constraint
12.What basic functionality are you expecting?|Machine will sort the packages based on opted combination.|Function
13.What will be the working hours of the machine?|Machine will work continuously.|Function
14.Anything else that you want to add regarding the sorter?|The machine will count each sorted object.|Function  
15.Should the machine work on batteries or direct power supply?|The machine will work on power supply|Function

### Following was the information obtained through basic research and customer interaction

**OBSERVATION AND LITERARY SURVEY**|**REQUIREMENTS**
-|-
1.Based on how the available sorting machines are working.|Sensors will be used to sense and sort objects.
2.Based on features of other competing products.|Machine should sort quickly.
3.Based on basic requirements of sorting machine as observed in market.|It should provide storage facility to accept as well as dispense the objects.
4.Based on the features expected by the client.|Machine should provide count of every sorted object
5.Notification about task completion.|Indication should be given.

### 1.1 List of design objectives

a)Machine must be user-friendly. (No much human interaction or complications should be involved)

b)Machine should sort on simple mechanisms and principles.

c)Machine should sort, in as much as less time possible.

d)Machine should be accurate in sorting.

e)Machine should cost less.

### 1.2 Prioritize identified design objectives

### Pairwise Comparison Chart

**Goals**|**Simplicity**|**Sort quickly**|**Easy to use**|**Sort Accurately**|**Score**
-|-|-|-|-|-
Simplicity |****|1|1|1|3
Sort Quickly|0|****|0|0|0
Easy to use|0|1|****|1|2
Sort Accurately|0|1|0|****|1

**Rank of objectives**

RANK|OBJECTIVES
-|-
1.|Machine should sort on simple mechanisms and principles.
2.|Machine must be user-friendly. (No much human interaction or complications should be involved)
3.|Machine should be accurate in sorting.
4.|Machine should sort, in as much as less time possible.

### Problem definition version 1.1

"Design a sorting machine; which adapts simple mechanisms and principles, is easy to use, sorts the objects based on shape, color and size. It should be accurate and quick at sorting. The process should be automated."

### 1.2 Identify the constraints

1. Cost of machine should not exceed Rs. 4000.
2. Machine should hold unsorted objects(maximum 30).
3. Dimensions of machine should be less than 1.5 ft x 1.5 ft x 1.5 ft
4. Machine should sort objects of green and black color only. 
5. Machine should sort tennis balls, T.T balls and cubes only.

### Problem definition version 1.2

"Design a sorting machine; which adapts simple mechanisms and principles, is easy to use, sorts the objects based on shape, color and size. It should be accurate and quick at sorting. The process should be automated. Cost of machine should not exceed Rs. 4000, also its dimensions should not go beyond 1.5 ft x 1.5 ft x 1.5 ft.The machine shall also have a storage facility to store unsorted objects. It should sort tennis balls, T.T balls and cubes(of dimensions(cm) 4 x 4 x 4) and the colors considered for sorting should be green and black only."

### 1.3 Establish Functions

1)Machine will accept the objects to be sorted.

2)Sorter will store the provided objects.

3)Machine will take objects one-by-one.

3)Sense the objects color, shape and size.

4)Machine will sort the objects.

5)Store the sorted objects in containers provided.

6)Display count of each sorted object.

7)Notify about task completion.

### Problem definition version 1.3

"Design a sorting machine; which adapts simple mechanisms and principles, is easy to use, sorts the objects based on shape, color and size. It should be accurate and quick at sorting. The process should be automated. Cost of machine should not exceed Rs. 4000, its dimensions should not go beyond 1.5 ft x 1.5 ft x 1.5 ft. The machine shall also have a storage facility to store unsorted objects. It should sort tennis balls, T.T balls and cubes(of dimensions(cm) 4 x 4 x 4) and the colors considered for sorting should be green and black only. The machine should accept the bulk of objects(maximum 30) and store them; further it should take unsorted objects one-by-one and sort them based on provided constraints. The sorter should provide with the count of each type of sorted objects, store them or have provision to cluster them and also notify about the task completion."