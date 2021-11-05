Kansas City Police Crime Data
This week you’ll read in a datafile containing crime information for 2019.  You will need to create the functions given below with the function signature given. Function signature means the definition of the name of the function as well as any parameters and return values.  There will again be a unit test file to assist you. Each one will also show an example in the shell.  Once you write a function you can just hit F5 and then call the function from the shell to test it with different values.

You can open the CSV files in excel to view it as rows and columns, but make sure you don’t save any changes.  You can also open the file in a text editor to see how it is actually stored character by character.

month_from_number
The month_from_number function takes an integer as a parameter and returns a string.  The parameter is expected to be 1 to 12 and returns the string result for the month.  The list of months is January, February, March, April, May, June, July, August, September, October, November, December

read_in_file function

The read_in_file function takes a filename as a string and returns a list of list of list of the contents.  Each sublist is a row from the file.  The file is expected to be a comma-separated value. You’ve been given 3 files with comma-separated values.

create_reported_date_dict function

The create_reported_date_dict function takes a list, which is the list of lists returned from the read_in_file function above and returns a dictionary where the key is a date of the year found in index 1, and the value is how many times crime occurred on that data as read from the file

create_reported_month_dict function
The create_reported_month_dictfunction takes a list, which is the list of lists returned from the read_in_file function above, and returns a dictionary where the key is the month of the offense, and the value is how many times a crime occurred on that data as read from the file.

create_offense_dict function
This function takes a list, again it is the list returned from the read_in_file function and returns a dictionary where the key is the offense (Arson, Burglary, etc)and the value is how many times that offense occurs.  The offense is column index 7.

create_offense_by_zip function
This function takes a list, again it is the list returned from the read_in_file function and returns a dictionary where the key is the offense (Arson, Burglary, etc) and the value is another dictionary. This sub dictionary has a key for the zip code and a value that is how many times this offense occurs in this zip code. In the example below, the vehicular offense occurred in zip code 64161 once and in 64125 once.  Arson occurred in zip code 64161 once.  The offense is column index 7, and Zipcode is column index 13.

Main Code
The program should ask the user for the file, use a try-except so if the read_in_file function throws an error you can loop and ask for a filename again.  It should then output the month that has the highest crime rate.  The offense that occurs the most, and then asks for an offense and output a formatted report of the zip code and how many times that offense occurs in that zip code.  It should use the dictionaries created from the functions already given.

Source_code:
![Image1Code1](https://github.com/NicholasJF/CS101L/blob/main/Assignment_9/Screen_Shots/Lab9code1.PNG)
![Image2Code12](https://github.com/NicholasJF/CS101L/blob/main/Assignment_9/Screen_Shots/Lab9code2.PNG)
![Image3Code3](https://github.com/NicholasJF/CS101L/blob/main/Assignment_9/Screen_Shots/Lab9code3.PNG)

First I Imported the CSV module. Then I start to create the functions. First I Create the month_from_number function. It Matchs the number entered to an appropriate value in a list containing all the months and returns that value. Next, I created a read_in_file function that opens and reads the CSV file and returns as a list. For the third function, I created a create_reported_date_dict function. The function takes the list from the read_in_file function as the argument. In the function, I created a dictionary. Then I run through the entire list. if the data exists in the dictionary add one to the value if not add the date and set the value to 1. For the Fourth function, I created a create_reported_month_dict function. The function takes the list from the read_in_file function as the argument. First I isolate the month from the rest of the date, by using split. In the function, I created a dictionary. Then I run through the entire list and when it encounters the month if the month exists in the dictionary add one to the valueif not add the date and set the value to 1. The next function I create is the create_offense_dict function. The function takes the list from the read_in_file function as the argument. In the function, I created a dictionary. Then I run through the entire list and if offense exists in the dictionary add one to the number if not add the date and set the value to 1. For the last function, I create the create_offense_by_zip function. This function like the rest took the list from the read_in_file as the argument. I create an empty dictionary. It runs through the entire list. I use if/elif/else statements. If the offense is not in the dictionary. I add the offense as a key to the dictionary and a nested dictionary as the value. The nested list has the key as the zip and the value as 1. If the offense is in the dictionary but not the zip then key-value pair of zip and a value of 1 are added to the nested dictionary. If both the offense and zip are in the dictionary the then value of the zip gets increased by 1. For the main code, I have a while loop that only exits the loop if the except block is not triggered with an error. If the error occurs the file name is reasked. Then I use the create_reported_month_dict. I used a for loop to find the max value and its corresponding key. I use the month_from_number to convert the key to the month. I display the month and the number of crimes in the period. Then I Use the create_offense_dict function using the same method as the method just prior, with the exception of not using month_from_number, I display the highest crime that occurred and the amount. Next, I ask the user for an offense. Using the create_offense_by_zip function with the list from read_in_file. First I check to ensure the crime is in the data, if not I reask. Then I Loop through the nested dictionary in the offense. Display each one and its respective value.

Output:
![Image4Out1](https://github.com/NicholasJF/CS101L/blob/main/Assignment_9/Screen_Shots/Lab9out1.PNG)
First I show that the program only runs with a correct file name. The program outputs the two lines. One shows the month with the most crime and the amount. The other shows the most committed crime and the amount. Next, I show that the code only runs when a correct crime is entered. Once entered it displays all zip codes with that crime and how many times it occured.