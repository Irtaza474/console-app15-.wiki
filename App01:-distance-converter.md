# App01: Distance Converter
## Description
This App allows the user to convert distances measured in one unit of distance into another unit of distance, for example it will convert a distance measured in miles into the same distance measured in feet.

## User Requirements 
### Basic Features (45%)
The application should:-

1. Output a heading with the name of the application and the name of the programmer.
2. Input any valid distance measured in miles
3. Convert that distance into feet
4. Output the equivalent distance in feet
5. Input a distance in feet and convert it to miles     
6. Input a distance in miles and convert it to metres     

The input and output should accept numbers that include the decimal point.     
This app can use the fact that 1.0 miles is exactly 5280 feet.      
This app can use the fact that 1.0 miles contains 1609.34 metres     

### Advanced Features (75%)
To develop these advanced features the whole application needs to be refactored and needs to make use of a static library class in order to avoid a serious amount of code duplication.

The Application should:

 7. Prompt the user to select which unit to convert from (Miles, Feet or Metres)
 8. Prompt the user to select which unit to convert to (Miles, feet or Metres)
 9. Convert the from distance entered into the to distance using the selected units.
10. Output the distance in the to distance units.     
11. Output an error message when an invalid distance is entered
12. Output an error message when an invalid unit choice is entered

### Outstanding Features (>=85%)
Only one of the the following features is required to achieve an outstanding application

13. A Mobile Phone App version of the distance converter or
14. A console version that offers a choice of at least 6 different units of length 
([See Unit Converters](https://www.unitconverters.net/))

## UML Design
### Activity Diagram
*The student should replace this diagram with their own activity or use case diagram using a different colour other than blue.*
![Activity Diagram](https://github.com/Irtaza474/console-app15-/blob/311121d1bfe9184b3c20ccf301a52b4d72f793d7/ConsoleAppProject/App01/UnitConverter/UML.png)
### Class Diagram
*The student should add a Class diagram of their completed App01 here*

## Required Screen Shots
### Screen Shot 1 
One Sample Conversion with valid data
![Screen Shot]


![Screen Shot](https://github.com/Irtaza474/console-app15-/blob/311121d1bfe9184b3c20ccf301a52b4d72f793d7/ConsoleAppProject/App01/UnitConverter/1.png)
### Screen Shot 2 
Entering an invalid distance. 
This should show a user entering an invalid number (a negative number or a number containing letters or symbols)
and the system display a sensible error message and prompts the user again.
![Screen Shot](https://github.com/Irtaza474/console-app15-/blob/311121d1bfe9184b3c20ccf301a52b4d72f793d7/ConsoleAppProject/App01/UnitConverter/3.png)
### Screen Shot 3
Entering an invalid choice of distance unit.
If choices of distance units are 1 to 3 then entering 4 should lead to an error message and a repeated request for a choice.
### Screen Shot 4
Screen shots showing that the outstanding features are working
![Screen Shot](https://github.com/Irtaza474/console-app15-/blob/311121d1bfe9184b3c20ccf301a52b4d72f793d7/ConsoleAppProject/App01/UnitConverter/4.png)

## Feature Testing
### Unit Testing (50% of Testing)
For the advanced features there should be 6 unit tests and the screen shot below should be replaced to show all 6 tests.

![Unit Testing](https://github.com/Irtaza474/console-app15-/blob/311121d1bfe9184b3c20ccf301a52b4d72f793d7/ConsoleAppProject/App01/UnitConverter/Test%20Cases%20Passed.png)

*This screen shot needs replacing by the students own unit testing*

### Valid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Miles to Feet | miles = 2.0 | 10560 |10560  | the result that was expected was right. |
| 02 | Feet to Miles | feet = 10560 | 2.0 |2.0  | it was the expected result again. |
| 03 | Miles to Metres | metres = 2.0 | 3218.69 |3218.69  | the expected result was same as answer. |
| 04 | Metres to Miles | metres = 3218.69 | 2.0 | 2.0 | results are right |
| 05 | Metres to Feet | metres = 2.0 | 6.56168 | 6.56 |it was same number but has been rounded to two figures|
| 06 | Feet to Metres | feet = 6.56168 | 2.0 | 2.0 |the answer was same as expected result.|

### Invalid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid distance | miles = 1.0m | Error Message & repeat|invalid input  |results as expected.|
| 02 | Invalid distance | miles = -50 | Error Message & repeat |Error! Distance can't be negative!|expected result |
| 03 | Invalid unit choice |  = 55 | Error Message & & repeat |it came up with error meessage and you got to repeat it.  | it is same as expected |

## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. We can add robust GUI to make it user freindly.
2. Desktop version of an app.
3. Website version of the application.
4. It can be improved to calculate every kind of measurement such as weight, volume etc.
5. All kinds of conversions can be provided, not limited to only 6 units.