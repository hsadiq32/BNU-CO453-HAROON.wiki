# App01: Distance Converter
## Description
This App allows the user to convert distances measured in one unit of distance into another unit of distance, for example it will convert a distance measured in miles into the same distance measured in feet.
## Features Stage 1
The application should:-
1. Output a heading with the name of the application and the name of the programmer.
2. Input any valid distance measured in miles
3. Convert that distance into feet
4. Output the equivalent distance in feet
The input and output should accept numbers that include the decimal point, and this app can use the fact that 1.0 miles is exactly 5280 feet.
## Features Stage 2
The application should:-
1. Output a heading with the name of the application and the name of the programmer.
2. Input miles and convert it to feet.
3. Input feet and convert it to miles
4. Input miles and convert it to metres
This app can use the fact that 1.0 miles contains 1609.34 metres
## Features Stage 3
The Application should:
1. Output a heading with the name of the application and the name of the programmer.
2. Prompt the user to select which unit to convert from (Miles, Feet or Metres)
3. Prompt the user to select which unit to convert to (Miles, feet or Metres)
4. Convert the from distance entered into the to distance using the selected units.
5. Output the distance in the to distance units.     
6. A Mobile Phone App version of the converter
## Design: UML Activity Diagram
### Stage 1
![Activity Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/AD_MilesToFeet.jpg)
### Stage 3
![Activity Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01_ActivityDiagram.jpg)
## Design: UML Class Diagram (10 Marks)
![App01 Class Diagram](https://github.com/hsadiq32/BNU-CO453-HAROON/blob/master/Images/App01/UML.PNG)

## Console Testing: Screen Shots (16 Marks)
![Screen Shot](https://github.com/hsadiq32/BNU-CO453-HAROON/blob/master/Images/App01/console1.PNG)
![Screen Shot](https://github.com/hsadiq32/BNU-CO453-HAROON/blob/master/Images/App01/console2.PNG)

## Unit Testing (24 Marks)
<img src="https://github.com/hsadiq32/BNU-CO453-HAROON/blob/master/Images/App01/UnitTest.PNG" width="700" /> 

## Web App Screen Shots (16 Marks)
![](https://github.com/hsadiq32/BNU-CO453-HAROON/blob/master/Images/App01/H.S.%20Home%20Page%20-%20CO453_WebApps%20-%20Google%20Chrome%2001_03_2021%2021_02_01.png)
![](https://github.com/hsadiq32/BNU-CO453-HAROON/blob/master/Images/App01/DistanceConverter%20-%20CO453_WebApps%20-%20Google%20Chrome%2002_03_2021%2017_13_08.png)
![](https://github.com/hsadiq32/BNU-CO453-HAROON/blob/master/Images/App01/Screenshot%202021-03-02%20171440.png)
![](https://github.com/hsadiq32/BNU-CO453-HAROON/blob/master/Images/App01/DistanceConverter%20-%20CO453_WebApps%20-%20Google%20Chrome%2002_03_2021%2017_13_39.png)
![](https://github.com/hsadiq32/BNU-CO453-HAROON/blob/master/Images/App01/DistanceConverter%20-%20CO453_WebApps%20-%20Google%20Chrome%2002_03_2021%2017_15_33.png)
## Testing: Black Box (30 Marks)
## Valid Data
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Miles to Feet | miles = 1.0 | 5280 | 5280 | ok |
| 02 | Miles to Feet | miles = 2.0 | 10560 | 10560 | ok |
| 03 | Feet to Miles | feet = 5280 | 1.0 | 1 | ok |
| 04 | Feet to Miles | feet = 10560 | 2.0 | 2 | ok |
| 05 | Miles to Metres | miles = 1.0 | 1609.34 | 1609.344 | ok |
| 06 | Miles to Metres | miles = 1.0 | 3218.69 | 3218.688 | ok |
| 07 | Metres to Miles | metres = 1609.34 | 1.0 | 0.999 | ok |
| 08 | Miles to Metres | metres = 3218.69 | 2.0 | 2 | ok |
| 09 | Metres to Feet | metres = 1.0 | 3.28084 | 3.281 | ok |
| 10 | Metres to Feet | metres = 2.0 | 6.56168 | 6.562 | ok |
| 11 | Feet to Metres | feet = 3.28084 | 1.0 | 1 | ok |
| 12 | Feet to Metres | feet = 6.56168 | 2.0 | 2 | ok |

## Invalid Data
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid distance | miles = 1.0m | Error Message | Invalid Input | pass |
| 02 | Invalid unit | choice = 55 | Error Message | Invalid choice | pass |
| 03 | Invalid number | choice = "miles" | Error Message | Invalid Input | pass |
## Evaluation (20 Marks)
1.	Allowing the user to reverse the units with a button or command would make the program more user friendly.
2.	Adding even more values into the program would increase the range of usability with the distance converter.
3.	Adding an option to change the significant figures (s.f.) of the results with the converter would be useful for large numbers, getting more/less accurate results when needed.
4.	The distance converter could be imported to other solutions such as a fuel economy calculator where the user needs to convert kilometres to miles for an mpg calculation.
5.	Add a method that describes the calculation to the user, step by step.
