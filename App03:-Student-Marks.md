# App03: Student Marks
## Description
The first version of this application will allow a tutor to enter a single mark of each of a list of students and it will convert that mark into a grade.  The application will then be able to calculate simple statistics and also calculate and display a student grade profile.
### Features
1. Output and display an application heading
2. Input a single mark for each of at least 10 students
3. Display a list of the students together with their mark and their grade
3. Calculate and display the mean mark, the minimum mark and the maximum mark
4. Calculate and display a grade profile (the percentage of students obtaining each grade)     
5. A Mobile phone version of the App which can save, open and edit the student and their marks

[This is a key tutorial illustrating how to create an SQL Database from C# classes based on Contoso University](https://docs.microsoft.com/en-gb/aspnet/core/data/ef-mvc/intro?view=aspnetcore-5.0)     

| Mark Range | Grade | Classification |
| :----: | :----: | ---- |
| 70-100 | A | First Class |
| 60-69 | B | Upper Second Class |
| 50-59 | C | Lower Second Class |
| 40-49 | D | Third Class |
| 0-39 | F | Fail |
## Design
### UML: Use Case Diagram (12 Marks)
<img src="https://github.com/hsadiq32/BNU-CO453-HAROON/blob/master/Images/App03/UML%20Activity%20Diagram.PNG" width="65%">

### UML: Class Diagram (16 Marks)
<img src="https://github.com/hsadiq32/BNU-CO453-HAROON/blob/master/Images/App03/UML%20Class%20Diagram.PNG" width="65%">

## Testing
### Example Screen Shots (36 Marks)

<img src="https://github.com/hsadiq32/BNU-CO453-HAROON/blob/master/Images/App03/webApp.png" width="100%">
<img src="https://github.com/hsadiq32/BNU-CO453-HAROON/blob/master/Images/App03/consoleApp.png" width="80%">

### Results of Unit Testing (44 Marks)
#### Unit Test

<img src="https://github.com/hsadiq32/BNU-CO453-HAROON/blob/master/Images/App03/Unit%20Testing.png" width="40%">

#### Valid Data Test
| Test Type | Input Data | Expected Result | Actual Result | Comment |
|:---:|-----|------|------|------|
| Test Grade A 100 Marks | Total: 100, Marks:100 | A | A | pass |
| Test Grade A 70 Marks | Total: 100, Marks:70 | A | A | pass |
| Test Grade A 80 Marks | Total: 100, Marks:80 | A | A | pass |
| Test Grade A 90 Marks | Total: 100, Marks:90 | A | A | pass |
| Test Grade A Random Loop Test: 1 | Marks:89 | A | A | pass |
| Test Grade A Random Loop Test: 2 | Marks:71 | A | A | pass |
| Test Grade A Random Loop Test: 3 | Marks:89 | A | A | pass |
| Test Grade A Random Loop Test: 4 | Marks:76 | A | A | pass |
| Test Grade A Random Loop Test: 5 | Marks:80 | A | A | pass |
| Test Grade B 60 Marks | Total: 100, Marks:60 | B | B | pass |
| Test Grade B Random Loop Test: 1 | Marks:68 | B | B | pass |
| Test Grade B Random Loop Test: 2 | Marks:69 | B | B | pass |
| Test Grade B Random Loop Test: 3 | Marks:63 | B | B | pass |
| Test Grade B Random Loop Test: 4 | Marks:60 | B | B | pass |
| Test Grade B Random Loop Test: 5 | Marks:62 | B | B | pass |
| Test Grade C 50 Marks | Total: 100, Marks:50 | C | C | pass |
| Test Grade C Random Loop Test: 1 | Marks:51 | C | C | pass |
| Test Grade C Random Loop Test: 2 | Marks:58 | C | C | pass |
| Test Grade C Random Loop Test: 3 | Marks:51 | C | C | pass |
| Test Grade C Random Loop Test: 4 | Marks:56 | C | C | pass |
| Test Grade C Random Loop Test: 5 | Marks:55 | C | C | pass |
| Test Grade D 40 Marks | Total: 100, Marks:40 | D | D | pass |
| Test Grade D Random Loop Test: 1 | Marks:41 | D | D | pass |
| Test Grade D Random Loop Test: 2 | Marks:46 | D | D | pass |
| Test Grade D Random Loop Test: 3 | Marks:44 | D | D | pass |
| Test Grade D Random Loop Test: 4 | Marks:44 | D | D | pass |
| Test Grade D Random Loop Test: 5 | Marks:43 | D | D | pass |
| Test Grade F 10 Marks | Total: 100, Marks:10 | F | F | pass |
| Test Grade F 20 Marks | Total: 100, Marks:20 | F | F | pass |
| Test Grade F 30 Marks | Total: 100, Marks:30 | F | F | pass |
| Test Grade F Random Loop Test: 1 | Marks:10 | F | F | pass |
| Test Grade F Random Loop Test: 2 | Marks:28 | F | F | pass |
| Test Grade F Random Loop Test: 3 | Marks:26 | F | F | pass |
| Test Grade F Random Loop Test: 4 | Marks:5 | F | F | pass |
| Test Grade F Random Loop Test: 5 | Marks:32 | F | F | pass |
| Test Percentage 10 | Total: 100, Marks:10 | 10% | 10% | pass |
| Test Percentage 100 | Total: 100, Marks:100 | 100% | 100% | pass |
| Test Percentage 20 | Total: 100, Marks:20 | 20% | 20% | pass |
| Test Percentage 30 | Total: 100, Marks:30 | 30% | 30% | pass |
| Test Percentage 40 | Total: 100, Marks:40 | 40% | 40% | pass |
| Test Percentage 50 | Total: 100, Marks:50 | 50% | 50% | pass |
| Test Percentage 60 | Total: 100, Marks:60 | 60% | 60% | pass |
| Test Percentage 70 | Total: 100, Marks:70 | 70% | 70% | pass |
| Test Percentage 80 | Total: 100, Marks:80 | 80% | 80% | pass |
| Test Percentage 90 | Total: 100, Marks:90 | 90% | 90% | pass |


#### Invalid Data Test
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid Name | name = "james345" | Error Message | "Only Alphabetical Characters are Allowed." | pass |
| 02 | Invalid Mark | marks = "24ksd" | Error Message | "Please enter a valid number." | pass |
| 03 | Mark Out Of Range | marks = 101 | Error Message | "The field Marks must be between 0 and 100." | pass |
| 04 | Blank Name | name = "" | Error Message | "Name is Required." | pass |
| 04 | Blank Mark | marks = "" | Error Message | "Marks is Required." | pass |


## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*

1.	An improvement to this system is to add user logins with different permissions, to allow students to view their data and teachers to view, add, modify and delete data.
2.	Adding an email service to email students their results would be a great way for the user to receive their data.
3.	Adding an option to convert other forms of media into student data would be a great improvement. For example, reading an excel table with all details needed and then adding all of the data in bulk into the student marks system.
4.	A limitation of the current system is not being able to change the test paper’s total marks to be used for other tests as it is set at out of 100 right now.
5.	An extension would be to allow to categories Students into classes and different test papers to increase the usability of the system.
