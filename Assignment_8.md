Weighted Grades
We’re going to work on something that is important to all students, grade weighting.  Our program will allow the user to enter 2 types of grades; Tests and Programs.  Each of our scores is assumed to be out of 100, so we only need the user's score.  The tests are 60% of a student's grade, while the assignments are 40%.  In order to calculate the final score, we multiply the mean score of the tests by 0.6 and add it to the mean of assignments multiplied by 0.4.
When we display scores we will also show them the low, high, mean, and standard deviation of their tests and assignments.
The mean is the average.  To calculate the mean you would sum all the values and divide by the number of values.  If the values we want a mean for are 5, 8, 4, 9 then the mean is 𝑚𝑒𝑎𝑛=(5+8+4+ 9) / 4
In this case, our mean is 6.5. The standard deviation is calculated by taking each value and subtracting the mean and squaring the value.  Divide the sum of those values by the number of values, and take the square root of that result.

Source_Code:
![Image1Code1](https://github.com/NicholasJF/CS101L/blob/main/Assignment_8/Screen_shots/Lab8code1.PNG)
![Image1Code1](https://github.com/NicholasJF/CS101L/blob/main/Assignment_8/Screen_shots/Lab8code2.PNG)
![Image1Code1](https://github.com/NicholasJF/CS101L/blob/main/Assignment_8/Screen_shots/Lab8code3.PNG)

Created 7 functions and the main code. The first function is the menu() function. It has an outer loop that continues until q is entered. The menu() displays all options and has if/else statements to check if the input is based on the options, it mostly runs through other functions. If 1 run functions tadd(). If 2 run trem(). If 3 or 6 clear lst. If 4 run aadd(). If 5 run arem(). If D run display(). If q break. tadd() and aadd() both require a list as an argument. They run the same try/exception and if/else statements to ensure the entered value is valid. If invalid redoes the function. The entered value is appended to the list. The only difference between the two is tadd() displays test instead of assignments in print text. trem() and arem() both require a list as an argument. They run the same try/exception and if/else statements to ensure the entered value is valid. The entered value is removed from the list. The only difference between the two is trem() displays tests instead of assignments in print text. display() runs print statements formatted with spaces to allow for better viewing. Below the title line the number of samples, min, max, average, and the standard deviation is displayed. The SD is gotten from running std(). std() works by doing the sd formula in code. The main code runs two empty lists that work as arguments in the menu() function, one list for tests another for assignments.

Out_put:
![Image1Code1](https://github.com/NicholasJF/CS101L/blob/main/Assignment_8/Screen_shots/Lab8out1.PNG)
![Image1Code1](https://github.com/NicholasJF/CS101L/blob/main/Assignment_8/Screen_shots/Lab8out2.PNG)
![Image1Code1](https://github.com/NicholasJF/CS101L/blob/main/Assignment_8/Screen_shots/Lab8out3.PNG)
![Image1Code1](https://github.com/NicholasJF/CS101L/blob/main/Assignment_8/Screen_shots/Lab8out4.PNG)

The Output shows all possible options from the menu function. The output also shows many of the possible outputs from the exceptions or else statements. The display() function when ran shows both when values are present and when they are not. It also shows the correct calculations.