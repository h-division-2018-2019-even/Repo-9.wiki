# Weights Assigned to Prioritised Objectives
|Objectives|Weightage|
-|-
|User-friendly|8|
|Strength|6|
|Portable|4|
|Safety|5|
|Precise|3|

## PUGH Chart
|Objectives|Weightage|Design Idea1|Design Idea2|Design Idea3|Design Idea4|
-|-|-|-|-|-
|User-friendly|8|+|+|Datum|--|
|Strength|6|0|++|Datum|0|
|Portable|4|+|0|Datum|+|
|Safety|5|-|+|Datum|0|
|Precise|3|++|0|Datum|-|
|+ Score||18|25||14|
|- Score||5|0||19|
|Total||13|25||-5|

# Justifications
|Design no|Objective|Score given|Justification|
-|-|-|-
|1|User-friendly|+|More commands are not required for this machine.|
||Strength|0|both the machines have same strength they can hold same amount of load.|
||Portable|+|the machine is light compared to the other.|
||Safety|-|trench drill may cause harm.|
||Precise|++|as the space for seeds is less one seed will be dropped at a time.|
|2|User-friendly|+|The machine is automatic so no complexity in handling.|
||Strength|++|It capacity of withholding load is high.|
||Portable|0|It is same as handy as the reference machine.|
||Safety|+|Machine contains bucket teeth like structure which are not so harmful.|
||Precise|0|No comparison|
|4|User-friendly|--|Mobile is used to give commands so the users may come across difficulties to handle.|
||Strength|0|carrying capacity is same so no comparison.|
||Portable|+|Its light weight so easy to carry.|
||Safety|0|No harmful parts so safe to use.|
||Precise|-|Not accurate as the seeds are dropped through wheels.|

# SELECTED DESIGN
![](https://user-images.githubusercontent.com/46972670/52896248-e411f080-31ea-11e9-9b7c-836010fd6d78.jpg)


# clustering of the subsystems
![](https://user-images.githubusercontent.com/46991433/53153002-19e51980-35dd-11e9-9aee-e7e758f22640.png)

# Identified list of subsystems
sl no.|Subsystems
-|-
1|Input unit
2|Storage unit
3|Sowing unit


# FUNCTIONAL TREE VS COMPONENT HIERARCHY
# FUNCTIONAL TREE
![](https://user-images.githubusercontent.com/46991433/53153101-63356900-35dd-11e9-8541-2b8700f2e883.png)
# COMPONENT HIERARCHY
![](https://user-images.githubusercontent.com/46991433/53153347-12724000-35de-11e9-9b7b-ae63041c5f4c.png)

# Interaction details:
Input unit
-
-|storage unit|sowing unit
-|-|-
Energy interaction|N|Y|
Data material|Y|Y
Material interaction|N|N
Spatial interaction|N|N

### Explanation:

* The battery is turned on by the input signal and the current is drawn by sowing system.
* The seed storage data is transfered when the input of command is given confirming that seed is stored.
* The input command for seed sowing transfered when the input of command is triggered.

Storage unit
-
-|Input unit|Sowing unit
-|-|-
Energy interaction|N|N
Data material|N|Y
Material interaction|N|Y
Spatial interaction|N|Y

### Explanation:
* The signal of the stored seed is passed.
* The seed stored are moved towards dispenser.
* There is a passage for seed towards dispenser from the storage system.

Sowing unit
-
-|Input unit|Storage unit
-|-|-
Energy interaction|N|N
Data material|Y|N
Material interaction|Y|N
Spatial interaction|N|N


### Explanation
* To dispense the seed we need the input signal.
* To dispense the seed data input is given.


