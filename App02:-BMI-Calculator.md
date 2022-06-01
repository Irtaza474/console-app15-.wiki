# App02: Body Mass Index Calculator
## Description
Your BMI, or Body Mass Index, is a measure of your weight compared to your height. Accurate assessments of obesity are important, as being overweight or obese significantly increases your risk of a variety of medical conditions including type 2 diabetes, heart disease and cancer.

For most adults, BMI gives a good estimate of your weight-related health risks. If your BMI is over 35, your weight is definitely putting your health at risk, regardless of the factors below. However, there are some situations where BMI may underestimate or overestimate these risks in the 25-35 BMI range. The main ones are:
1. Children
2. Pregnant women.
3. Muscle Builders
4. BAME: Black, Asian and other minority ethnic groups.

## Basic Features (aprox. 45%)
1. Output a heading and a introduction explaining the application
2. Prompts the use to enter their weight and height.
3. Calculates and displays their BMI value.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
6. Outputs the WHO (World Health Organisation) weight status as illustrated below

| WHO Weight Status | BMI kg/m<sup>2</sup> |
| ----- | ------- |
| Underweight | < 18.50 |
| Normal      | 18.5 - 24.9 |
| Overweight  | 25.0 - 29.9 |
| Obese Class I | 30.0 - 34.9 |
| Obese Class II | 35.0 - 39.9 |
| Obese Class III | >= 40.0 |

## Advanced Features (75%)
4. Allows users a choice of imperial units or metric units        
**Imperial Units:** weight in stones and pounds, height in feet and inches    
**Metric Units:** weight in Kilograms, height in metres
5. Calculates and displays their BMI value in imperial or metric.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
    * BMI = (weight in pounds) x 703 / (height in inches)<sup>2</sup>
7. Add code to your project so that the use can choose between App01 and App02
8. Displays a message explaining to BAME groups their extra risks.
9. Outputs error message when an invalid number is entered
10. Outputs an error message when an invalid choice is entered

![Imperial BMI Units](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI%20Classification%20Imperial.png)

## Outstanding Features (85%)
11. A Mobile Phone App version of the calculator or
12. Adding adjustments for BAME, and Children

## Design
### UML Activity Diagram
![Screen Shot](https://github.com/Irtaza474/console-app15-/blob/master/ConsoleAppProject/App02/BMICalculator/UML.png)
### UML Class Diagram (10 Marks)
![Screen Shot](https://github.com/Irtaza474/console-app15-/blob/master/ConsoleAppProject/App02/BMICalculator/UML%20class.jpeg)
## Testing
### Console Screen Shots
*The student should add one or more example screen shot(s) here which shows the application from start to finish*
1. Starting the Application
2. Inputting values
3. Outputting results
4. Displaying a message to BAME groups    

*Please replace this example console screen shot*    

![Screen Shot](https://github.com/Irtaza474/console-app15-/blob/master/ConsoleAppProject/App02/BMICalculator/Screenshot%20(212).png)  

![Screen Shot](https://github.com/Irtaza474/console-app15-/blob/master/ConsoleAppProject/App02/BMICalculator/Screenshot%20(213).png)


![Screen Shot](https://github.com/Irtaza474/console-app15-/blob/master/ConsoleAppProject/App02/BMICalculator/Screenshot%20(214).png)

![Screen Shot](https://github.com/Irtaza474/console-app15-/blob/master/ConsoleAppProject/App02/BMICalculator/Screenshot%20(215).png)


### BMI Chart Used

![BMI Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI_Chart.jpg)

### Black Box **OR** Unit Tests 
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Underweight min | height = 1.625, weight = 45.5 | BMI = 17 | 17 | its the same  |
| 02 | Underweight max | height = 1.625, weight = 47.1 | BMI = 18 |18  | its same result |
 03| Underweight max | height = 1.525, weight = 44.1 | BMI = 16 |18 | the answer is different |
 04| Underweight max | height = 1.525, weight = 42.1 | BMI = 17 | 18 |the answer is not same as expected result  |
 05| Underweight max | height = 6'1 weight = 8 stone 4 pounds | BMI = 16 |15 | the answer is different |
 06| Underweight max | height = 5 feet, weight = 7 stones | BMI = 17 | 19 |the answer is not same as expected result  |
 07| healthy | height = 5 feet,8 inches weight = 9 stones | BMI = 19| 19 |the expected result is the same|
 08| healthy | height = 1.72 = 65kg | BMI = 20 | 21 |the answer is not the same expected result.|
 09| healthy | height = 1.60 = 55kg | BMI = 18 | 21 |the answer is not same as expected result but is healthy.|
 10| healthy | height = 1.30 weight = 48 kg | BMI = 20 | 28 |the answer is not same as expected result but is overweight.|
 11| overweight | height = 5 feet,6 inches weight = 9 stones | BMI = 26| 20 |the expected result is not the same as actual result|
 12|overweight | height = 1.72 = 85kg | BMI = 27 | 28 |the answer is not the same expected result but is overweight.|
 13| overweight| height = 1.60 = 73kg | BMI = 18 | 21 |the answer is not same as expected result but is healthy.|
 14| overweight | height = 1.40 weight = 48 kg | BMI = 20 | 28 |the answer is not same as expected result but is overweight.|
 15| obese | height = 5 feet,2 inches weight = 11 stones | BMI = 26| 20 |the expected result is not the same as actual result|
 12|obese | height = 1.52 = 75kg | BMI = 27 | 28 |the answer is not the same expected result but is overweight.|
 13| obese| height = 1.60 = 73kg | BMI = 18 | 21 |the answer is not same as expected result but is healthy.|
 14| obese | height = 1.40 weight = 48 kg | BMI = 20 | 28 |the answer is not same as expected result but is overweight.|







*The student should either create a table of Black Box tests which tests the lowest and highest values for each health category and for each unit system (Metric and Imperial) (24 tests) OR should create 24 Unit tests*     
*Alternatively one unit system could be tested using Black Box tests and the other using Unit Tests.  This must be shared if working as pair programmers*

## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. Improvement, Extension or limitation
2. Improvement, Extension or limitation
3. Improvement, Extension or limitation
4. Improvement, Extension or limitation
5. Improvement, Extension or limitation