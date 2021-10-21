Fuel Economy
In this lab, we’ll write a program to read through a file containing information about fuel economy and output the results to a file above a threshold that the user gives.  If the user wants to see all vehicles with a combined mpg greater than 50, then your program will output that information to the file of their choosing.  The information is tab-delimited.  When you read a line from the file, the values are separated by the tab character \t.  There are many ways to split this string data. Your program will need to ask the user for a minimum fuel economy, and be able to handle nonfloat data being entered.  It should continually ask for a correct value.  It should also make sure they don’t enter a value less than or equal to zero or greater than 100.  The program will ask for an input file and should loop until the user gives a valid file that can be opened.  It should also 
CS101LPage 2of 3ask for an output file.  While a FileNotFoundError won’t be thrown trying to open a file in write mode, it can generate an IOError.When writing out to the output file, you should output the Year, Make and Model left-justified by 40 spaces and the mpg right justified by 10 spaces. Your program should also be able to handle an incorrect combinedmpg column as in vehicles2.txt.  When a bad value that can’t be converted is encountered, you should warn the user and give the year, make and model that had the error.

Source_Code:
![Image1Code1](https://github.com/NicholasJF/CS101L/blob/main/Assignment_7/Screen_Shots/Lab7Code1.PNG)
![Image2Code2](https://github.com/NicholasJF/CS101L/blob/main/Assignment_7/Screen_Shots/Lab7Code2.PNG)
![Image3Code3](https://github.com/NicholasJF/CS101L/blob/main/Assignment_7/Screen_Shots/Lab7Code3.PNG)

Output:
![Image4Output1](https://github.com/NicholasJF/CS101L/blob/main/Assignment_7/Screen_Shots/Lab7Out1out1.PNG)
![Image5Output2](https://github.com/NicholasJF/CS101L/blob/main/Assignment_7/Screen_Shots/Lab7Out1.PNG)
![Image6Output3](https://github.com/NicholasJF/CS101L/blob/main/Assignment_7/Screen_Shots/Lab7Out2out2.PNG)
![Image7Output4](https://github.com/NicholasJF/CS101L/blob/main/Assignment_7/Screen_Shots/Lab7Out2-1.PNG)
![Image8Output5](https://github.com/NicholasJF/CS101L/blob/main/Assignment_7/Screen_Shots/Lab7Out2-2.PNG)
![Image9Output6](https://github.com/NicholasJF/CS101L/blob/main/Assignment_7/Screen_Shots/Lab7Out2-3.PNG)
