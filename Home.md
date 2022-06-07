# 1.Problem Defination
## Need Statement:
PN toy company wants to develop new type of toys with launching and throwing mechanisms durable and safe to handle.
### 1.1 Question and Answer
                  Table 1:Question and Answer
|S.NO| Questions| Answers| Objective| Function| Constraint|
|----|---------|--------|----------|---------|-----------|
|1|Which type of launching device do you want?|Toy launching| yes|-|-|
|2|It should be made up of which type of material?|it should be made up of fiber like material.| yes|-|-|
|3|Device should indicate the process of start and end?|yes it should indicate |-|yes|-|
|4|How much distance should it cover  after launching?| Near around 1 to 2 meters.| | |yes|
|5|Can you give example for which kind of ball do you want to launch?| light weighted balls|-|-|yes|
|6| The launcher should be fixed or movable?| It should be movable.|yes|-|-|
|7| It should be automated or manual?| It should be automated.|yes|-|-|
|8| What is your budget?| It should not exceed 3000.|-|-| yes|
|9|How many such type of launcher do you want?| Nearly around 10,000.|-|-| yes|
|10|What should be its dimension?| It should be 14*14 inches|-|-| yes|
|11|what should be its weight?| It should be light weighted.|-|-| yes|
|12|What are other features should be expected?| It should attract to the children and it should be safe to use.|-| yes|-|
### 1.2 Basic survey and requirements
           Table 2:obervation from a literature survey
|S.NO|Observations from surveys|Requirements|
|----|-----------------------|------------|
|1|Weight of device|It should be easy to carry and transportable|
|2|Cost|The device should be built with minimum budget|
|3|Materials to be used|Light weighted and good mechanical strength|
|4|No of balls to be launched|The device should launch 2-3 balls per minute|
### 1.3 Identifying Clients Objectives
           Table 3: Objectives identified
|S.No|Objectives|
|----|----------|
|1|Device should me automatic|
|2|Device should be user friendly|
|3|Device should be portable|
|4|Device material should be sustainable and durable|
#### Problem definition version 1.3.1:-
Design a automatic ball launching device,which should be portable,durable and user friendly.
### 1.4 Identify constraints
            Table 4:Identified constraints
|s.no|constraints|
|----|-----------|
|01|Device should be light weighted|
|02|Dimensions should be 14*10*10 inches|
|03|It should not exceed rupees 3000 |
|04|It should launch light weighted balls|
#### Problem definition version 1.4.1:-
Design a automatic ball launching device,which should be portable,durable and user friendly. Device cost should not exceed more than 3000 rupees and it should be light weighted, device should not exceed the volume of 14 inches and it should launch light weighted balls.
### 1.5 Establish Functions
|s.no|Functions|
|----|---------|
|01|Hold the ball|
|02|Indicate the process of start|
|03|Launch the ball|
|04|Indicate the completion of launching|
####  Problem definition version 1.5.1:-
Design a automatic ball launching device,which should be portable,durable and user friendly.Device cost should not exceed more than 3000 and it should be light weighted, device should not exceed the volume of 14 inches and it should launch light weighted balls.Device should hold the ball, indicate the process of start,launch the ball and indicate the process of completion.
# 2.Conceptual Design and Product Architecture
## 2.1 Establishing Functions
|S.No|Functions|
|----|---------|
|01|Hold the ball|
|02|Sense the ball|
|03|Indicate the process of starting|
|04|Launch the ball|
|05|Indicate the process of completion|
## 2.2 Function tree
  
<img src="https://user-images.githubusercontent.com/105427388/172288092-410beb40-4c36-4da9-b96e-6f73ed1815f3.png" height=600 width=600>


## 2.3 Functional Clustering
<img src="https://user-images.githubusercontent.com/105427388/172288217-5d1baf2b-ca94-46cb-a712-9291ee015674.png" height=600 width=600>

## 2.4 Sub Systems Identified
1.Handling unit

2.Target unit

3.Indicator unit

## 2.5 Establishing Means-Morphological Chart
|s.no|Functions|Means1|means2|means3|
|----|---------|------|------|------|
|01|Holding object|Cylindrical|Circular|Rectangular|
|02|Sensor|IR sensor|Weight sensor|
|03|Indication|Light indication|Buzzer|
|04|Launching type|Straigth|parabolic|vertical|
|05|Mechanism|Belt|Gear|

## 2.6 Concept Generation
#### 2.6.1 Concept 1
<img src ="https://user-images.githubusercontent.com/105427401/171663031-4f1af692-4887-4f23-9796-b2caa91f433b.png" height=400 width=600>


#### 2.6.1 Concept 2
<img src="https://user-images.githubusercontent.com/105427401/171663549-66ed31dc-ab06-4ec7-bb4a-cfb36d8b9d0a.png" height=400 width=600>



#### 2.6.1 Concept 3
<img src="https://user-images.githubusercontent.com/105427401/171664616-15fe475a-1f29-4b72-8a38-396347926876.jpeg" height=400 width=600>




#### 2.6.1 Concept 4
<img src="https://user-images.githubusercontent.com/105427401/171681240-9c54bc32-8630-4229-8b51-84a01d5b5c21.png" height=400 width=600>

## Pughchart
|s.no| Design Objectives| Weights| Design 1|Design 2|Design 3|Design 4|
|----|----------------|-------|-------|-------|-------|-------|
|1|Safety|9|++|+|datum|-|
|2|Ease of use|7|++|+|datum|+|
|3|Portability|7|+|++|datum|-|
|4|Use of standard parts|6|++|+|datum|++|
|5|Cost|3|-|--|datum|+|
| |score(+)| |49|35|0|25|
| |score(-)| |3|6|0|13|
| |total| |46|29|0|12|



##  Selected design:--
<img src ="https://user-images.githubusercontent.com/105427401/171663031-4f1af692-4887-4f23-9796-b2caa91f433b.png" height=600 width=700>





 












