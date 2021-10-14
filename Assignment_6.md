Caesar Cipher
The Caesar Cipher is an encryption/decryption method that shifts the alphabet.  For instance, if you have a cipher that shifts by 1, A would become B, B would become C, Z would wrap and become A.  To decrypt that cipher you simply shift by -1.  It is a very simple cipher that is easily broken.  http://en.wikipedia.org/wiki/Caesar_cipherWe need you to write a utility that Encodes and Decodes a Cipher.  The Rules. The main program loop should ask the user if they want to
1. Encode a string

2. Decode a string

Q. Quit

If the user chooses anything other than 1, 2, or Q, they get an error and it tries again. If they want to encrypt a word or sentence, ask for the phrase and then ask for the # to shift by, once you encrypt the string, output the result to the user. If they want to decrypt a word or sentence, ask for the string and the # of to shift by.  Then display the decrypted string to the user. Go back to the main menu until they select quit. 

Program Requirements:

Development Notes : The string module has some useful constants.  Strings of only upper case characters, lower case characters, digits.

>>> import string

>>> string.ascii_uppercase'ABCDEFGHIJKLMNOPQRSTUVWXYZ'

>>>Strings have two methods that could be useful.  .lower()and .upper().  These methods return a string that is lowercased or upper cased respectively.abcLower = "ABC".lower()  # abcLower is "abc"abcUpper = "abc".upper()  # abcUpper is "ABC"
The membership operator in can be useful as well, but is not required.
Strings have a method .find() that will return a -1 if the substring or character provided is not in the string.

>>> "ABC".find("Z")-1

>>> "ABC".find("A")0

>>>String indexing will probably be useful here as well. •You can use the Python chr() and ord() function get the numeric value of each character and change it back to a character.

>>> ch = "A"

>>> ch_value = ord(ch)

>>> ch'A'

>>> ch_value65

>>> ch_new = chr(ch_value + 2)

>>> ch_new'C'

Source_Code:
![Image1Code1](https://github.com/NicholasJF/CS101L/blob/main/Assignment_6/Screen_shots/lab6code1.PNG)
![Image2Code2](https://github.com/NicholasJF/CS101L/blob/main/Assignment_6/Screen_shots/lab6code2.PNG)
The source code has 3 separate functions that do most of the work. The basic premise of both the encrypt and decrypt functions are to uppercase all characters that are a part of the string to be encrypted or decrypted. Then both will have all characters slit into separate elements in a list. Each element except spaces will be converted according to the amount the user wants them to be moved. The ord() chr() method was used. Once done the list is joined into one string then returned. The only difference with the decrypted is the characters move in the inverse of what is entered. The last function only displays a menu with all options, and returns try again if none are entered. These options are encrypted, decrypted, or quit. What they have entered is returned. The main code functions with an outer while loop that keeps running the program until a q or Q is returned from the last function. The encrypted and decrypted function is run based on what is returned from the last function. Printed statements are used to ask the user what text they want to be encrypted or decrypted and how many spaces moved. Either the encrypted or decrypted function is ran based on what they want.

Output:
![Image3Output1](https://github.com/NicholasJF/CS101L/blob/main/Assignment_6/Screen_shots/lab6%20output1.PNG)
The output shows a wise range of strings being encrypted or decrypted based on what the user entered in the menu. The strings are modified/moved based on what the user wants. Finally the user quits the program.