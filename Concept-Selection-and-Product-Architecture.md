## Below Are The Identified And Prioritized Objectives 
1. Safe
1. Ease to use
1. Cost efficient
1. Crawling 
1. Attractive

##  Assign Weight-age For The Stated Objectives

|Objectives| Weightage|
|----|----|
| Safe|10|
| Ease to use|08|
| Cost efficient|06|
| Crawling |04|
| Attractive|03|

## PUGH Chart
|Objectives| Design Idea 1| Design Idea 2 |Design Idea 3|Design Idea 4|
|----|----|----|----|----|
| Safe|-|Datum|+|++|
| Ease to use|-|Datum|00|-|
| Cost efficient|--|Datum|-|--|
| Crawling |+|Datum|00|++|
| Attractive|+ |Datum|+|+|
|+ SCORE|+07|00|+13|+31|
|- SCORE|-30|00|-06|-20|
|TOTAL|-23|00|+07|+11|

## The Best Concept Selected Is _Design 4_

## Justification
|Design Idea No|Objectives | Score Given |Justification|
|----|----|----|----|
|1|Safe|-|As the bot performs flipping action during its motion , Hence its not safe when compared to datum|
| |Ease to use|-|The motion of the bot is controlled by gesture control,Hence it is not so easy to use when compared to datum|
 ||Cost efficient |--|The outer surface is covered by high quality metal sheets|
 ||Crawling |+|Its has some extra features of rotating its legs by 360 degrees|
 ||Attractive|+|its is more attractive when compared to datum|
|||||
|2| Safe|00|Datum|
||Ease to use|00|Datum|
||Cost efficient|00|Datum|
||Crawling |00|Datum|
||Attractive|00|Datum|
|||||
|3|Safe|+|its has less sharp edges when compared to datum|
||Ease to use|00|Both have same complicity of usage| 
||Cost efficient|-|for the outer surface it require metal sheet|
||Crawling |00|Both have same features|
||Attractive|+|It is more attractive than datum|
|||||
|4|Safe|++|It has no sharp edges , Hence it is safe when compared to datum|
||Ease to use|-|It has some more complicity when compared datum|
||Cost efficient|--|The datum will use dc motor for the mechanism where as this uses high torque 6 servo motors|
||Crawling |++|It can crawl,rotates its leg about 360 degrees |
||Attractive|+|It is more attractive when compared to datum|

## Clustering Of Subsystems

![](https://github.com/e-division-2019-2020-odd/Repo-05/blob/master/componts%20(1).png)
## Identified list of Sub-systems :

1. User Input
1. Controlling unit
1. Sensing
1. User Acknowledgement  

## Function Tree VS Component Hierarchy :
![](https://github.com/e-division-2019-2020-odd/Repo-05/blob/master/untion%20tree%20VS%20Component%20Hierarchy.png)

## System Interaction Details Table :

||Interactions|Controlling unit|sensing| User Acknowledgement|
|----|----|----|----|----|
|          | Data     |Yes|Yes|No|
|User input|Energy    |Yes|Yes|No|
|          |Material  |No|No|No|
||Spatial Arrangement |No|No|No|


||Interactions|User input|Sensing| User Acknowledgement|
|----|----|----|----|----|
|                 |Data               |No|Yes|Yes|
|controlling unit |Energy             |No|Yes|Yes|
|                 |Material           |No|No|No|
|                 |Spatial Arrangement|No|No|No|

||Interactions|User input|Controlling unit| User Acknowledgement|
|----|----|----|----|----|
|        |Data                 |No|Yes|Yes|
|sensing |Energy               |No|Yes|Yes|
|        |Material             |No|No|No|
|        |Spatial Arrangement  |No|No|No|

||Interactions|User input|Controlling unit|Sensing|
|----|----|----|----|----|
|                     |Data               |No|Yes|Yes|
| User Acknowledgement|Energy             |No|No|No|
|                     |Material           |No|No|No|
|                     |Spatial Arrangement|No|No|No|






