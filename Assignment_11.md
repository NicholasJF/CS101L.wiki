**Clock**

We’ll use our skills to create a clock class that can keep track of hours, minutes, and seconds. You should be able to create an instance with values for hours, minutes, and seconds.  You’ll want to make a new class with a __ini__ method.  You’ll want to set the attributes for an hour, minute, and second in the init.

__str__ method

Create a string override method so that the hour, minute, seconds output with a nice 24-hour format style.  It should output as 02:10:15 for the example above.  In order to output leading zeros, you can use .format like below.

Adding to our clock example tick method

Create a tick() method for the clock.  When a tick gets called, it should increment the # of seconds.  If the number of seconds is 60 or over, then then we increment the number of minutes and set seconds to 0.  If the number of minutes gets set to 60 or over, then we increment the hours

Changing the clock type

We’ll want to add a new default argument to the init method which will be the clock type.  The parameter will default to 0, which means a 24-hour clock.  The other option 1 would indicate a 12-hour clock.  The internal clock will remain unchanged, but our output when printed will change depending on what type of clock is represented.  The 12-hour clock will only show hours 1 -12, with am or pm.  00:00:20 would be 12:00:20 am.  While 12:00:20 would be 12:00:20 pm

Clock Program

Using the clock class we've built create a program to ask a user for hours, minutes and seconds, and create a clock based on that.  Then write a loop that calls tick() once a second and then sleeps for a second.  Use the time module to sleep.  Try the example below for using time.

Source_code:
![Image1Code1](https://github.com/NicholasJF/CS101L/blob/main/Assignment_11/Screen_shots/Lab11code1.PNG)
![Image1Code1](https://github.com/NicholasJF/CS101L/blob/main/Assignment_11/Screen_shots/Lab11code2.PNG)
First I created a class called clock. in the init def I passed self, hour, minute, second, and clocktype as the argument. The clocktype is by default 0. In init I also had self.half which using if and else statements to set it either to am or pm. This is based on what the 24 hour is when called. Next self.hour1 is converted to a 12-hour clock based on the self.hour, this is done with if/else statements. Next, the __str__ method is defined. I return either the 12-hour clock format or a 24-hour clock format depending on the clocktype. The final part of the class is the tick method Using if/else statements  I either add one to the second or set it to zero when it's 59 seconds and add 1 to minute. The same is applied to when minute and adds 1 to an hour. If the hour is 24 then the whole clock is reset to zero upon the tick. For the main code first I import time. I ask for the user to input hour, minute, and second. This is done by using a for loop to run through each option that is in a list. The answers are appended to a blank list. Using try/except and if/else statements I ensure only valid inputs are entered. Finally, I use a while True to continuously print the clock, tick time, and time.sleep(1). This is done to repeat every second.
Output:

![Image1Code1](https://github.com/NicholasJF/CS101L/blob/main/Assignment_11/Screen_shots/Lab11out1.PNG)
![Image1Code1](https://github.com/NicholasJF/CS101L/blob/main/Assignment_11/Screen_shots/Lab11out2.PNG)
![Image1Code1](https://github.com/NicholasJF/CS101L/blob/main/Assignment_11/Screen_shots/Lab11out3.PNG)
The output shows the user entering the input and both possible clock types. Each clock type shows the tick method in action and how it changes a second, minute, and an hour. 