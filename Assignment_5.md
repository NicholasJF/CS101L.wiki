Check Digit

A check digit is a digit that is used in a string or value that determines if the rest of the value is correct.  A formula applied to the rest of the values is applied and the value is compared against the check digit, if they are equal, then the number was likely valid.  If they are not, then a character may have been entered incorrectly. Check digits are used in ISBN library book numbers, VIN numbers on your car, Credit Card Numbers, and almost any place where data entry errors are likely to happen and must be avoided. You will want to use functions to break the program down as much as possible into smaller tasks.  While you are testing you may also want to show code words so that it is easier to test. We’ve again given you a set of unit tests to pass.  We have not defined the functions in the solution but will give you the function signatures that are required.  You may add extra functions.

Check Digit Program

The Linda Hall library wants to come up with a new library card numbering system for students.  The card number’s first 5characters areA-Z, which will normally be the first five characters of the student's name.  The next character at index 5is a string value of either 1, 2, or 3 which represents the different schools; SCE, School of Law, or College of Arts and Sciences.  The character at index 6is either 1, 2, 3, or 4.  These are the grade levels; Freshman, Sophomore, Junior, and Senior. The next 2 characters are 0-9, and the last character at index 9 is the check digit to verify the previous values.  The last character is also 0-9.
The formula is the sum of all the values at indexes from 0-8.  The value at each position is the value of the character multiplied by the index+1.  We take the modulus of the final value and 10 to get the check digit value.
Validations
When a user enters a number, the final item evaluated is the check digit, but we can validate several things before the check digit.
  •Length of the card # value is 10 characters
  •First 5 characters can only be A-Z
  •The 6thcharacter (at index 5) can only be 1, 2, or 3.
  •The 7thcharacter (at index 6) can only be 1, 2, 3, or 4.
  •The 8th, 9th, and 10thcharacter (index 7, 8, and 9) can only be [0-9]

**get_school function** should take a string as a parameter and return a string based on what school the library card is used for. Index 5 value. 1 returns School of Computing and Engineering SCE. 2 returns School of Law. 3 returns College of Arts and Sciences. Any other value invalid School

**get_grade function** should take the library card as a string parameter and return a string indicating what grade of the student. Index 6. 
Value 1 returns Freshman, 2 returns Sophomore, 3 returns Junior,4 returns Senior, 5 returns Invalid Grade.

**character_value function** takes a single character as a string parameter and returns an integer representation of that value.  A returns 0, B returns 1, Z returns 25.

**get_check_digit function** should take the library card as a string parameter and return an integer with the value of the check digit. Using the formula and method above, here are some values for input and responses.

**verify_check_digit function** takes a library card number as a string and returns a tuple (2 values) a boolean and if the library card is valid then if the error is, the input string is not length 10; then it returns False, "The length of the number given must be 10." If the error is, one of the first 5 characters is not [A-Z], then returns False, "The first 5 characters must be A-Z, the invalid character is at 3 is %." If the error is one of the characters from index 7-9 is not [0-9]; then it returns False, "The last 3 characters must be 0-9, the invalid character is at 7 is X." If the error is the character at index 5 is not a 1, 2 or 3; then it returns False "The sixth character must be 1 2 or 3." If the error is the character at index 6 is not a 1, 2, 3, or 4; then it returns False, "The seventh character must be 1 2 3 or 4." If the error is the check digit at index 9 is not correct; then it returns false, "Check Digit X does not match calculated value Y." If no error it returns True, ""

Source_Code:

![Image2Code1](https://github.com/NicholasJF/CS101L/blob/main/Assignment_5/Screen_shots/Code1.PNG)
![Image2Code2](https://github.com/NicholasJF/CS101L/blob/main/Assignment_5/Screen_shots/Code2.PNG)
![Image2Code3](https://github.com/NicholasJF/CS101L/blob/main/Assignment_5/Screen_shots/Code3.PNG)
First, the string module is imported for use in the character_value function. Next, I defined the character_value function. The function took an uppercase letter and returned a digit. In the pattern of A=1, B=2,...Z=26. Next, I defined the get_check_digit function. I set total = 0. After that, I had two for loops each cover one half of  1-9. In the loop with letters, the first loop, I used the character_value function one the character and times (1+index). The second loop did the same only with the int() function instead ofcharacter_value around the input character. Next, I defined the verify_check_digit function. The function a bunch of if/elif/else statements to check for each error. Inside of each if/elif/else statement was a unique piece of code checking for individual errors as described above. If no ifs are returned False then an else returns True. Next, the get_school function is defined. The get_school function uses if statements to assign the school based on index 5. If 1 then School of Computing and Engineering SCE. If 2 then School of Law. If 3 then College of Arts and Sciences. Finally, the get_grade function is defined with a bunch of if statements. Each if statement assigns with either Freshman, Sophomore, Junior, or Senior based on the index containing 1, 2, 3, or 4. The main code contains the title using print statements. Next, is an outer while loop that breaks if the user hits enter instead of entering a card number. The code asks the user to input their card number. Using the verify_check_digit function I check for any errors. If True, no errors, is returned then an if statement will print their grade and school. If False is returned then it prints the error assigned from the verify_check_digit function.
Output:

![Image4Output1](https://github.com/NicholasJF/CS101L/blob/main/Assignment_5/Screen_shots/Output2.PNG)
![Image5Output2](https://github.com/NicholasJF/CS101L/blob/main/Assignment_5/Screen_shots/Output1.PNG)
The majority of errors were displayed in the Output screenshot. This includes not having letters in the first five characters, not having the correct seventh digit, the incorrect check digit, and incorrect length. The output also shows a couple of possible correct card numbers that can be entered. Such as VWXYZ34592.