**Word Count**

In this Exam, you will ask the user for a text file to read. You’ll want to read all the words and output a count of the words that are used the most. ( We’ll only be concerned with words that have a length greater than 3 ) 

Don’t forget to remove any punctuation from the beginning and ending of the word. In the previous sentence, words should be counted once. Not word followed by a period.

Output the top 10 words that are used most. With the most frequently used words at the top. Exclude all words that are 3 characters or less.

Output the number of words that appear only once. (How many words are only used once) (Only words more than 3 characters)

Output how many unique words there are. (Only words more than 3 characters)

Recover gracefully from the user providing an invalid file.

You may not finish it all, but work out as much as you can in an orderly manner. Plan your time efficiently

Source_code:
![Image1Code1](https://github.com/NicholasJF/CS101L/blob/main/Assignment_10/Screen_Shots/Lab10code1.PNG)
![Image1Code1](https://github.com/NicholasJF/CS101L/blob/main/Assignment_10/Screen_Shots/Lab10code2.PNG)
![Image1Code1](https://github.com/NicholasJF/CS101L/blob/main/Assignment_10/Screen_Shots/Lab10code3.PNG)

First define a function called get_file(). The function will use a while outer loop in conjunction with a try/except that will continue to ask the try until no error occurs. The try will ask for a file as input. Then open the file. The file will have its lines read and then closed. The list made from the lines will be returned. The Next function to define will be word_list(). It takes the list from the previous function as the argument.  The function runs through the lines of the elements of the list and operates them by spaces. This is done to separate each word. Next, each word in the list will be filtered and divided into a further nested list. The filter removes all non-letters. The new list is returned. The next function is count_dict. It takes the list from the previous function as the argument. First, the list established an empty list and dictionary. Then the function first runs through the list and adds words that are over 3 to the empty list (the letters are rejoined to make complete words in the new list). Then using for in conjunction with if/else statements it runs through the entire list and when it encounters the word if the word exists in the dictionary add one to the number if not add the word and set the value to 1. Dict is sorted by values. It returns the dictionary. The final function uses words_once takes the dictionary from the previous function as the argument. The function uses a counter to count all words if they have a value of 1. The Main code Uses all functions above with the arguments described above. Then the main code uses a print statement to display a title, the top ten words, the # of words that occur once, and the # of unique words in the file.

Output:

![Image1Code1](https://github.com/NicholasJF/CS101L/blob/main/Assignment_10/Screen_Shots/Lab10out1.PNG)

The output first shows that when an incorrect file name is entered it will reask for the name. Next on the screen, it displayed a title, the top ten words, the # of words that occur once, and the # of unique words in the file.
