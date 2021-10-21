Fuel Economy
In this lab, we’ll write a program to read through a file containing information about fuel economy and output the results to a file above a threshold that the user gives.  If the user wants to see all vehicles with a combined mpg greater than 50, then your program will output that information to the file of their choosing.  The information is tab-delimited.  When you read a line from the file, the values are separated by the tab character \t.  There are many ways to split this string data. Your program will need to ask the user for a minimum fuel economy, and be able to handle nonfloat data being entered.  It should continually ask for a correct value.  It should also make sure they don’t enter a value less than or equal to zero or greater than 100.  The program will ask for an input file and should loop until the user gives a valid file that can be opened.  It should also 
CS101LPage 2of 3ask for an output file.  While a FileNotFoundError won’t be thrown trying to open a file in write mode, it can generate an IOError.When writing out to the output file, you should output the Year, Make and Model left-justified by 40 spaces and the mpg right justified by 10 spaces. Your program should also be able to handle an incorrect combinedmpg column as in vehicles2.txt.  When a bad value that can’t be converted is encountered, you should warn the user and give the year, make and model that had the error.

Source_Code:
![Image1Code1](https://github.com/NicholasJF/CS101L/blob/main/Assignment_7/Screen_Shots/Lab7Code1.PNG)
![Image2Code2](https://github.com/NicholasJF/CS101L/blob/main/Assignment_7/Screen_Shots/Lab7Code2.PNG)
![Image3Code3](https://github.com/NicholasJF/CS101L/blob/main/Assignment_7/Screen_Shots/Lab7Code3.PNG)
First I Create the min_mpg function. This gets the minimum fuel economy from the user. The bounds of what they should enter are 1-100, I used If/elif/else statements to ensure it was inside the bounds. If they entered an inappropriate value I used an exception to repeat the function. If the user num passes all the mpg is returned. Next, I created a function, get_file, that asks the user to enter the vehicle file. Using exceptions if the user enters a FileNotFound, the function will tell them then repeat. The file will be opened and then returned. Next, I created a function, IOError, that does much the same as the above function. The major difference is the exception is for IOError and it's being written not read. The next function I made, called file_split_list, took the open file that is being read and created a nest list. With each line being a list and each line being a part of a bigger list. This is done by reading the lines of the file and then splitting each line then appending it to an empty list. The final function created was  file_output. This took the list from above, the min_mpg, and the outfile. The function used a for loop to go through each line in the list and if the value was equal to or greater then it would write it to the list in the format above. If the data was Value Error then an exception would run and tell the user of the value error. In the main code, the functions were run, and then the files were closed.
Output:

![Image4Output1](https://github.com/NicholasJF/CS101L/blob/main/Assignment_7/Screen_Shots/Lab7Out1out1.PNG)
![Image5Output2](https://github.com/NicholasJF/CS101L/blob/main/Assignment_7/Screen_Shots/Lab7Out1.PNG)
![Image6Output3](https://github.com/NicholasJF/CS101L/blob/main/Assignment_7/Screen_Shots/Lab7Out2out2.PNG)
![Image7Output4](https://github.com/NicholasJF/CS101L/blob/main/Assignment_7/Screen_Shots/Lab7Out2-1.PNG)
![Image8Output5](https://github.com/NicholasJF/CS101L/blob/main/Assignment_7/Screen_Shots/Lab7Out2-2.PNG)
![Image9Output6](https://github.com/NicholasJF/CS101L/blob/main/Assignment_7/Screen_Shots/Lab7Out2-3.PNG)

![Image4Output1](https://github.com/NicholasJF/CS101L/blob/main/Assignment_7/Screen_Shots/Lab7Out1out1.PNG)
![Image5Output2](https://github.com/NicholasJF/CS101L/blob/main/Assignment_7/Screen_Shots/Lab7Out1.PNG)
![Image6Output3](https://github.com/NicholasJF/CS101L/blob/main/Assignment_7/Screen_Shots/Lab7Out2out2.PNG)
![Image7Output4](https://github.com/NicholasJF/CS101L/blob/main/Assignment_7/Screen_Shots/Lab7Out2-1.PNG)
![Image8Output5](https://github.com/NicholasJF/CS101L/blob/main/Assignment_7/Screen_Shots/Lab7Out2-2.PNG)
![Image9Output6](https://github.com/NicholasJF/CS101L/blob/main/Assignment_7/Screen_Shots/Lab7Out2-3.PNG)

The Outputs show possible invalid entries and how they are repeated. It also shows if the program is run correctly then the file will output a file. The output files are also shown.