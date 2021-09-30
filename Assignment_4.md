Welcome to the CS101L wiki!

Creating Functions: Functions make it much easier to debug a program as well.  You can call the function from the command line multiple times to make sure it functions correctly.  Once you are satisfied you can call the functions in your program and be confident that the results will be consistent.

Slots: In this program, you are going to simulate a slot machine in Pierson Hall.  The slot machine has 3 reels and each reel will have numbers ranging from 1 to 10.  The user can choose how many chips they start out with.  They are allowed to wager between 1 to the amount of bank they currently have on each spin.  If they match 3 numbers, they will win 10 times their wager.  If they match 2 numbers they will win 3 times their wager.

Lab05.py: You will start out with the lab05.py program.  Notice that it has been stubbed out with functions and much of the main program has been written.  Most of your work will just be in making each CS101L function work correctly. This can help you see how you can break a program down into smaller sub-problems which makes design and testing much easier. All of these functions have been stubbed out to return a literal value.  You can actually run the program and see it running. For testing below, make sure that any functions are before the if __name__ == “__main__” section, and anything in the main portion of the program is indented under this if statement.

Slot_UnitTests.py: Slot_UnitTests will run your functions and check for valid results.  They don’t test everything, but if you get all the tests passing then you'll have a pretty good indication that you’ve written most of the functions effectively. You can edit and run the Slot_UnitTests.py in python just like your program. However, make sure you save your lab05.py program before you run the tests.  It can’t tell that you’ve got some unsaved changes in the editor.

play_again() function: The play_again () function will ask the user if they want to play again.  It will return True if the user enters Y or YES regardless of the case.  The function will return False if the user enters N or NO.  If the user enters anything else then it will warn the user and ask them to enter another value.

get_wager(bank : int) -> int:function: This function should return an integer.  It asks the user how many chips they want to wager. It must be greater than 0, and less than or equal to the bank. Otherwise, the user gets warned and they are prompted until they enter a valid value.

get_slot_results() -> tuple: function: Returns 3 random reels at once.  It returns them as a tuple.  Notice you can return 3 integers all In the same return-separated by a comma.  Notice in the main program we can assign them to 3 variables when the function is called.  Each reel is a random number between 1 and 10 inclusive.

get_matches(reela, reelb, reelc) -> int:function: This function returns 3 if all 3 reels match, 2 if there are 2 matching reels and 0 otherwise.

get_bank() -> int:function: Ask the user for how many chips they want to start with.  Must be greater than 0 and less than 101.  If not valid entry then it will warn the user and keep asking until they enter valid input and return the valid input.

get_payout(wager, matches):function: Returns the payout based on the # of matches and the wager.  It assumes that the bank did not automatically initially subtract the wager.  If matches are 3, then the payout is 10 times the wager and subtract the wager.  If matches are 2 then the payout is 3 times the wager and subtract the wager.  If a match is 0, then the payout is the negative of the wager.

Finishing the program: You will have to modify the main program in order to finish, but most of the work is done and you can see how functions make the main program much smaller, more compact, easier to comprehend, and debug.
Source_code:
![Image1Code1](https://github.com/NicholasJF/CS101L/blob/main/Assignment_4/Screenshots/Lab5Code1.PNG)
![Image2Code2](https://github.com/NicholasJF/CS101L/blob/main/Assignment_4/Screenshots/Lab5Code2.PNG)
![Image3Code3](https://github.com/NicholasJF/CS101L/blob/main/Assignment_4/Screenshots/Lab5Code3.PNG)

Output:
![Image4Output1](https://github.com/NicholasJF/CS101L/blob/main/Assignment_4/Screenshots/Lab5Output1.PNG)
![Image5Output2](https://github.com/NicholasJF/CS101L/blob/main/Assignment_4/Screenshots/Lab5Output2.PNG)
