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
![Activity Diagram](https://github.com/VincentA55/CO453ConsoleApp15/blob/master/ConsoleAppProject/Images/App03UML.png)
### UML: Class Diagram (16 Marks)
![Class Diagram](https://github.com/VincentA55/CO453ConsoleApp15/blob/master/ConsoleAppProject/Images/App03ClassDiagram.png)
## Testing
### Example Screen Shots (36 Marks)
![Example](https://github.com/VincentA55/CO453ConsoleApp15/blob/master/ConsoleAppProject/Images/App03Example1.png)

#This giveGiveMarksTesting() method gives every student a random mark between 0 and 101, for testing purposes

![Example](https://github.com/VincentA55/CO453ConsoleApp15/blob/master/ConsoleAppProject/Images/App03Example2.png)


#Web Screenshots

![Web1](https://github.com/VincentA55/CO453ConsoleApp15/blob/master/ConsoleAppProject/Images/App03Web1.png)
![Web2](https://github.com/VincentA55/CO453ConsoleApp15/blob/master/ConsoleAppProject/Images/App03Web2.png)

### Results of Unit Testing (44 Marks)
![Testing](https://github.com/VincentA55/CO453ConsoleApp15/blob/master/ConsoleAppProject/Images/App03Testing1.png)
## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. Improvement : Adding Grade descriptions to a students stats
2. Extension : Option to remove students or add new ones
3. Extension: Unable to input grades for a specific student
4. Improvement : Include a method to input grades for all student at once for testing purposes
5. Improvement : Different colour depending on the grade