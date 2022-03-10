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

12. A Mobile Phone App version of the distance converter or
13. A console version that offers a choice of at least 6 different units of length 
([See Unit Converters](https://www.unitconverters.net/))

## UML Design
### Activity Diagram
*The student should replace this diagram with their own activity or use case diagram using a different colour other than blue.*
![Activity Diagram](https://github.com/Haider540/haider/blob/master/ConsoleAppProject/App01/ulm.JPG)
### Class Diagram
![Activity Diagram](https://github.com/Haider540/haider/blob/master/ConsoleAppProject/App01/unittesting12.JPG)
*The student should add a Class diagram of their completed App01 here*

## Required Screen Shots
### Screen Shot 1 
One Sample Conversion with valid data
*The student must replace this screen shot with a similar one containing their name.*

![Screen Shot](https://github.com/Haider540/haider/blob/master/ConsoleAppProject/App01/image1.JPG)
### Screen Shot 2 
Entering an invalid distance. 
This should show a user entering an invalid number (a negative number or a number containing letters or symbols)
and the system display a sensible error message and prompts the user again.
![Screen Shot](https://github.com/Haider540/haider/blob/master/ConsoleAppProject/App01/image2.JPG)
### Screen Shot 3
Entering an invalid choice of distance unit.
If choices of distance units are 1 to 3 then entering 4 should lead to an error message and a repeated request for a choice.
![Screen Shot](https://github.com/Haider540/haider/blob/master/ConsoleAppProject/App01/image3.JPG)
### Screen Shot 4
Screen shots showing that the outstanding features are working
![Screen Shot](https://github.com/Haider540/haider/blob/master/ConsoleAppProject/App01/image1.JPG)

## Feature Testing
### Unit Testing (50% of Testing)
For the advanced features there should be 6 unit tests and the screen shot below should be replaced to show all 6 tests.

![Unit Testing](https://github.com/Haider540/haider/blob/master/ConsoleAppProject/App01/unittesting.JPG)

*This screen shot needs replacing by the students own unit testing*

### Valid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Miles to Feet | miles = 2.0 | 10560 |10560  | |
| 02 | Feet to Miles | feet = 10560 | 2.0 |2.0  | |
| 03 | Miles to Metres | metres = 2.0 | 3218.69 |3218.69  | |
| 04 | Metres to Miles | metres = 3218.69 | 2.0 |2.0  | |
| 05 | Metres to Feet | metres = 2.0 | 6.56168 |6.56168  | |
| 06 | Feet to Metres | feet = 6.56168 | 2.0 |21.527821  |random result |

### Invalid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid distance | miles = 1.0m | Error Message & repeat| Error Message and Restart  | different code |
| 02 | Invalid distance | miles = -50 | Error Message & repeat | Restart and error message  |code is different |
| 03 | Invalid unit choice | choice = 55 | Error Message & & repeat | Restart and error message |code is different |

## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. add 7 different units.
2. only allow numbers not letters for example if I put H it will not allow it.
3. make my calculate distance much more simpler instead of doing each of them separately. 
4. there are some errors in the results because of the rounding.
5. do an option to back to the previous selection.