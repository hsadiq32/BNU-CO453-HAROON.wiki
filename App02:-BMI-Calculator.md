# App02: Body Mass Index Calculator
## Description
Your BMI, or Body Mass Index, is a measure of your weight compared to your height. Accurate assessments of obesity are important, as being overweight or obese significantly increases your risk of a variety of medical conditions including type 2 diabetes, heart disease and cancer.

For most adults, BMI gives a good estimate of your weight-related health risks. If your BMI is over 35, your weight is definitely putting your health at risk, regardless of the factors below. However, there are some situations where BMI may underestimate or overestimate these risks in the 25-35 BMI range. The main ones are:
1. Children
2. Pregnant women.
3. Muscle Builders
4. BAME: Black, Asian and other minority ethnic groups.
## Features
1. Output a heading and a introduction explaining the application
1. Allow the use a choice of imperial (weight in stones and pounds, height in feet and inches) or metric units (weight in Kg, and height in metres)
2. Prompts the use to enter their weight and height.
3. Calculates and displays their BMI value.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
    * BMI = (weight in pounds) x 703 / (height in inches)<sup>2</sup>
4. Outputs the WHO (World Health Organisation) weight status as illustrated below
5. Displays a message explaining to BAME groups their extra risks.
6. A Mobile Phone App version of the calculator

| WHO Weight Status | BMI kg/m<sup>2</sup> |
| ----- | ------- |
| Underweight | < 18.50 |
| Normal      | 18.5 - 24.9 |
| Overweight  | 25.0 - 29.9 |
| Obese Class I | 30.0 - 34.9 |
| Obese Class II | 35.0 - 39.9 |
| Obese Class III | >= 40.0 |
## Design
### UML Activity Diagram
![Activity Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App02_ActivityDiagram.jpg)
### UML Class Diagram (10 Marks)

<img src="https://github.com/hsadiq32/BNU-CO453-HAROON/blob/master/Images/App02/UML.PNG" width="700" />  

## Testing
### Console Screen Shots (12 Marks)

1. Starting the Application
2. Inputting values
3. Outputting results
4. Displaying a message to BAME groups  

<img src="https://github.com/hsadiq32/BNU-CO453-HAROON/blob/master/Images/App02/Console%20Screen%20Shots.PNG" width="700" />      
  
### Web Screen Shots (12 Marks)  

<img src="https://github.com/hsadiq32/BNU-CO453-HAROON/blob/master/Images/App02/H.S.%20Home%20Page%20-%20CO453_WebApps%20-%20Google%20Chrome%2001_03_2021%2021_02_01.png" width="400" />   
<img src="https://github.com/hsadiq32/BNU-CO453-HAROON/blob/master/Images/App02/BmiCalculator%20-%20CO453_WebApps%20-%20Google%20Chrome%2001_03_2021%2020_40_37.png" width="400" />    
<img src="https://github.com/hsadiq32/BNU-CO453-HAROON/blob/master/Images/App02/BmiCalculator%20-%20CO453_WebApps%20-%20Google%20Chrome%2001_03_2021%2020_41_23.png" width="400" />    
<img src="https://github.com/hsadiq32/BNU-CO453-HAROON/blob/master/Images/App02/BmiCalculator%20-%20CO453_WebApps%20-%20Google%20Chrome%2001_03_2021%2020_41_40.png" width=400" />    
<img src="https://github.com/hsadiq32/BNU-CO453-HAROON/blob/master/Images/App02/BmiCalculator%20-%20CO453_WebApps%20-%20Google%20Chrome%2001_03_2021%2020_42_16.png" width=400" />     
<img src="https://github.com/hsadiq32/BNU-CO453-HAROON/blob/master/Images/App02/BmiResultM%20-%20CO453_WebApps%20-%20Google%20Chrome%2002_03_2021%2015_04_37.png" width=400" />  
<img src="https://github.com/hsadiq32/BNU-CO453-HAROON/blob/master/Images/App02/BmiResultM%20-%20CO453_WebApps%20-%20Google%20Chrome%2002_03_2021%2015_05_09.png" width=400" />  
<img src="https://github.com/hsadiq32/BNU-CO453-HAROON/blob/master/Images/App02/BmiResultM%20-%20CO453_WebApps%20-%20Google%20Chrome%2002_03_2021%2015_05_56.png" width=400" />  
 
### BMI Chart Used
![BMI Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI_Chart.jpg)
### Black Box **OR** Unit Tests (48 Marks)
*The student should either create a table of Black Box tests which tests the lowest and highest values for each health category and for each unit system (Metric and Imperial) (24 tests) OR should create 24 Unit tests*     
*Alternatively one unit system could be tested using Black Box tests and the other using Unit Tests.  This must be shared if working as pair programmers*

### Valid Data
| Test No. | Test Type | Input Data | Expected Result | Actual Result | Comment |
|:---:|-----|------|------|------|------|
| 01 |  Imperical 5ft0 NormalBMI | Feet: 5, Inches:0, Weight:135 | 26 | 26.4 | pass |
| 02 |  Imperical 5ft0 ObeseClassIBMI | Feet: 5, Inches:0, Weight:180 | 35 | 35.2 | pass |
| 03 |  Imperical 5ft0 ObeseClassIIBMI | Feet: 5, Inches:0, Weight:210 | 41 | 41 | pass |
| 04 |  Imperical 5ft0 ObeseClassIIIBMI | Feet: 5, Inches:0, Weight:250 | 40=< | 48.8 | pass |
| 05 |  Imperical 5ft0 OverweightBMI | Feet: 5, Inches:0, Weight:155 | 30 | 30.3 | pass |
| 06 |  Imperical 5ft0 UnderWeightBMI | Feet: 5, Inches:0, Weight:100 | 19 | 19.5 | pass |
| 07 |  Imperical 5ft6 NormalBMI | Feet: 5, Inches:6, Weight:135 | 21 | 21.8 | pass |
| 08 |  Imperical 5ft6 ObeseClassIBMI | Feet: 5, Inches:6, Weight:180 | 29 | 29 | pass |
| 09 |  Imperical 5ft6 ObeseClassIIBMI | Feet: 5, Inches:6, Weight:210 | 34 | 33.9 | pass |
| 10 |  Imperical 5ft6 ObeseClassIIIBMI | Feet: 5, Inches:6, Weight:400 | 40=< | 64.6 | pass |
| 11 |  Imperical 5ft6 OverweightBMI | Feet: 5, Inches:6, Weight:155 | 25 | 25 | pass |
| 12 |  Imperical 5ft6 UnderWeightBMI | Feet: 5, Inches:6, Weight:100 | 16 | 16.1 | pass |
| 13 |  Imperical 6ft0 NormalBMI | Feet: 6, Inches:0, Weight:155 | 21 | 21 | pass |
| 14 |  Imperical 6ft0 ObeseClassIBMI | Feet: 6, Inches:0, Weight:215 | 29 | 29.2 | pass |
| 15 |  Imperical 6ft0 ObeseClassIIBMI | Feet: 6, Inches:0, Weight:250 | 34 | 33.9 | pass |
| 16 |  Imperical 6ft0 ObeseClassIIIBMI | Feet: 6, Inches:0, Weight:400 | 40=< | 54.2 | pass |
| 17 |  Imperical 6ft0 OverweightBMI | Feet: 6, Inches:0, Weight:190 | 25 | 25.8 | pass |
| 18 |  Imperical 6ft0 UnderWeightBMI | Feet: 6, Inches:0, Weight:105 | 14 | 14.2 | pass |
| 19 |  Imperical 6ft4 NormalBMI | Feet: 6, Inches:4, Weight:175 | 21 | 21.3 | pass |
| 20 |  Imperical 6ft4 ObeseClassIBMI | Feet: 6, Inches:4, Weight:240 | 29 | 29.2 | pass |
| 21 |  Imperical 6ft4 ObeseClassIIBMI | Feet: 6, Inches:4, Weight:290 | 35 | 35.3 | pass |
| 22 |  Imperical 6ft4 ObeseClassIIIBMI | Feet: 6, Inches:4, Weight:400 | 40=< | 48.7 | pass |
| 23 |  Imperical 6ft4 OverweightBMI | Feet: 6, Inches:4, Weight:210 | 25 | 25.6 | pass |
| 24 |  Imperical 6ft4 UnderWeightBMI | Feet: 6, Inches:4, Weight:135 | 16 | 16.4 | pass |
| 25 |  Metric 152CM NormalBMI | CM: 1.52, Weight:61.235 | 26 | 26.5 | pass |
| 26 |  Metric 152CM ObeseClassIBMI | CM: 1.52, Weight:81.6466 | 35 | 35.3 | pass |
| 27 |  Metric 152CM ObeseClassIIBMI | CM: 1.52, Weight:95.2544 | 41 | 41.2 | pass |
| 28 |  Metric 152CM ObeseClassIIIBMI | CM: 1.52, Weight:113.398 | 40=< | 49.1 | pass |
| 29 |  Metric 152CM OverweightBMI | CM: 1.52, Weight:70.3068 | 30 | 30.4 | pass |
| 30 |  Metric 152CM UnderWeightBMI | CM: 1.52, Weight:45.3592 | 19 | 19.6 | pass |
| 31 |  Metric 167CM NormalBMI | CM: 1.67, Weight:61.235 | 21 | 22 | pass |
| 32 |  Metric 167CM ObeseClassIBMI | CM: 1.67, Weight:81.6466 | 29 | 29.3 | pass |
| 33 |  Metric 167CM ObeseClassIIBMI | CM: 1.67, Weight:95.2544 | 34 | 34.2 | pass |
| 34 |  Metric 167CM ObeseClassIIIBMI | CM: 1.67, Weight:181.437 | 40=< | 65.1 | pass |
| 35 |  Metric 167CM OverweightBMI | CM: 1.67, Weight:70.3068 | 25 | 25.2 | pass |
| 36 |  Metric 167CM UnderWeightBMI | CM: 1.67, Weight:45.3592 | 16 | 16.3 | pass |
| 37 |  Metric 182CM NormalBMI | CM: 1.82, Weight:70.3068 | 21 | 21.2 | pass |
| 38 |  Metric 182CM ObeseClassIBMI | CM: 1.82, Weight:97.5224 | 29 | 29.4 | pass |
| 39 |  Metric 182CM ObeseClassIIBMI | CM: 1.82, Weight:113.398 | 34 | 34.2 | pass |
| 40 |  Metric 182CM ObeseClassIIIBMI | CM: 1.82, Weight:181.437 | 40=< | 54.8 | pass |
| 41 |  Metric 182CM OverweightBMI | CM: 1.82, Weight:86 | 25 | 26 | pass |
| 42 |  Metric 182CM UnderWeightBMI | CM: 1.82, Weight:47.6272 | 14 | 14.4 | pass |
| 43 |  Metric 193CM NormalBMI | CM: 1.93, Weight:79.3787 | 21 | 21.3 | pass |
| 44 |  Metric 193CM ObeseClassIBMI | CM: 1.93, Weight:108.862 | 29 | 29.2 | pass |
| 45 |  Metric 193CM ObeseClassIIBMI | CM: 1.93, Weight:131.542 | 35 | 35.3 | pass |
| 46 |  Metric 193CM ObeseClassIIIBMI | CM: 1.93, Weight:181.437 | 40=< | 48.7 | pass |
| 47 |  Metric 193CM OverweightBMI | CM: 1.93, Weight:95.2544 | 25 | 25.6 | pass |
| 48 |  Metric 193CM UnderWeightBMI | CM: 1.93, Weight:61.235 | 16 | 16.4 | pass |

### Invalid Data
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid unit | choice = 23 | Error Message | Invalid choice | pass |
| 02 | Invalid weight | weight = "24ksd" | Error Message | Invalid Input | pass |
| 03 | Invalid height | feet = "test" | Error Message | Invalid Input | pass |

### Unit Testing
<img src="https://github.com/hsadiq32/BNU-CO453-HAROON/blob/master/Images/App02/UnitTest.PNG"/> 

## Evaluation (20 Marks)
1.	An improvement could be adding other factors such as gender, age and ethnicity to affect the BMI score would make the program more accurate and accustomed to the user.
2.	Allowing the user to save, log and view there BMI statistics in an SQLite database would be a great extension to the program, making the program more useful being multi-functional.
3.	Using external fixed factors such as a 100m race can be linked to body-fat percentage, which can then be interpolated into the program providing detailed results even with limited professional apparatus.
4.	A limitation of my Web App is that it requires a web browser to view and interact with the code, making it less user friendly than simply an app coded in android studio for mobile devices. 
5.	Another improvement could be to allowing a wider range of units for height and weight to be entered for extra flexibility.
