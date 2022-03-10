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
![Activity Diagram](https://github.com/Haider540/haider/blob/master/ConsoleAppProject/App02/uml.JPG)
*The student should add an activity diagram here summarising the program activities*
### UML Class Diagram (10 Marks)
![Activity Diagram](https://github.com/Haider540/haider/blob/master/ConsoleAppProject/App02/unittesting.JPG)
*The student should add a full class diagram here*
## Testing
### Console Screen Shots
*The student should add one or more example screen shot(s) here which shows the application from start to finish*
1. Starting the Application
2. Inputting values
3. Outputting results
4. Displaying a message to BAME groups    

*Please replace this example console screen shot*    

![BMI Calculator](https://github.com/Haider540/haider/blob/master/ConsoleAppProject/App02/image21.JPG) 
![BMI Calculator](https://github.com/Haider540/haider/blob/master/ConsoleAppProject/App02/image22.JPG)    

### Web Screen Shots 
*Please replace or remove these web example screen shots*    

<img src="https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Web_BMI_Input.jpg" width="400" />    
<img src="https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Web_BMI_Menu.jpg" width=400" />    
<img src="https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Web_BMI_Output.jpg" width=400" />     
    
### BMI Chart Used

![BMI Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI_Chart.jpg)

### Black Box **OR** Unit Tests 
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Underweight min | height = 5'3, weight = 45.5 | BMI = 17 |17  |correct result  |
| 02 | Underweight max | height = 5'3, weight = 47.1 | BMI = 18 |18  |correct result  |
| 03 |healthy  | height = 5'3, weight = 54.5 | BMI 21 | 21 | correct result |
| 04 |healthy  | height = 5'5, weight = 59.1 | BMI 21 | 21 | correct result |
| 05 |healthy  | height = 5'7, weight = 65.9 | BMI 22 | 22 | correct result |
| 06 |healthy  | height = 5'9, weight = 61.4 | BMI 20 | 20 | correct result |
| 07 |underweight | height = 5'4, weight = 45.5 | BMI 17 | 17 | correct result |
| 08 |underweight | height = 5'6, weight = 50 | BMI 17 | 17 | correct result |
| 09 |underweight | height = 5'8, weight = 54.5 | BMI 18 | 18 | correct result |
| 10 |underweight | height = 5'10, weight = 56.8 | BMI 18 | 18 | correct result |
| 11 |overweight  | height = 5'6, weight = 70.5| BMI 25 | 25 | correct result |
| 12 |overweight  | height = 5'9, weight = 81.8 | BMI 26 | 26 | correct result |
| 13 |overweight  | height = 6, weight = 90.9 | BMI 27 | 27 | correct result |
| 14 |overweight  | height = 6'2, weight = 97.7 | BMI 27 | 27 | correct result |
| 15 |extremely obese  | height = 5, weight = 93.2 | BMI 40 | 40 | correct result |
| 16 |extremely obese  | height = 5, weight = 95.5 | BMI 41 | 41 | correct result |
| 17 |extremely obese  | height = 5, weight = 97.7 | BMI 42 | 42 | correct result |
| 18 |extremely obese  | height = 5'1, weight = 97.7 | BMI 40 | 40 | correct result |
| 19 |obese | height = 5'5, weight = 84.1  | BMI 30 | 30 | correct result |
| 20 |obese | height = 5'8, weight = 93.1  | BMI 31 | 31 | correct result |
| 21 |obese | height = 5'11, weight = 97.7 | BMI 30 | 30 | correct result |
| 22 |obese | height = 5'7, weight = 90.9  | BMI 31 | 31 | correct result |
| 23 |Underweight | height = 5'6, weight = 50.0| BMI = 17 |17 |correct result |
| 24 |Underweight | height = 5'8, weight = 54.5 | BMI = 18 |18 |correct result |


*The student should either create a table of Black Box tests which tests the lowest and highest values for each health category and for each unit system (Metric and Imperial) (24 tests) OR should create 24 Unit tests*     
*Alternatively one unit system could be tested using Black Box tests and the other using Unit Tests.  This must be shared if working as pair programmers*

## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. show how much they need to gain or lose to be normal.
2. explanation how BMI affects health.
3. a GUI
4. the inches and feet to be written together.
5. ways to get better so give examples