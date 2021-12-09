Unit Testing

Automated testing is an important skill for developers.  You can easily run a multitude of tests to make sure your functions and classes work as intended.  As you add functionality it will give you the peace of mind to know you haven’t broken anything.

Create a Program and a Test module

1. Create a new python program, called Grades.py
2. Create a function called total that takes a parameter called values that is a list of numbers and returns a float value, which is the total of all the numbers in the list that is passed.
3. From the shell test your function.
4. Create another python program that we’ll use to test our function with different values.   Put it in the same directory and name it Assignment15_Grades.py
5. Import unittest and Grades as the top, and add the rest of the following code.

import unittest

import Grades

class Grade_Test(unittest.TestCase):

    def test_total_returns_total_of_list(self):

        result = Grades.total([1, 10, 22])

        self.assertEqual(result, 33, "The total function should return 33")

unittest.main()

6. Run Assignment15_Grades.  It should run all the tests and show you that there were zero errors.

7.
----------------------------------------------------------------------Ran 1 test in 0.008s

OK

>>> 

8.Try changing the name of the method from test_total_returns_total_of_list to total_returns_total_of_list.  Run it again.  Notice that it didn’t run any tests.  The method inside of our class has to start with a test at the beginning of the name.  Otherwise, unittest won’t call it a test.

9.Renamed the method back to test_total_returns_total_of_list

10. Write another method called test_total_returns_0, which tests that total will return zero when passed a list with no items.   Grades.total([])

11. Make sure your program has 2 tests that pass.

Create and Test a new function

1. Create a new function in Grades called average that takes a parameter called values that is a list of numbers and returns a float value.  The return value is the average of values passed.  Average is the sum of all the values divided by how many values in the list.

2. Create a test called test_average_one that will test that average returns 5.33333 when passed the list 2, 5, 9.  Since the average may return a float, it makes it hard to test for the exact value.  Recall that 0.3 doesn’t equal 0.1 + 0.2 in python, since 0.30000000000000004.

    a.In order to test if a value is almost equal to another value we can use.

    b.self.assertAlmostEqual( result, comparison, decimal_places )self.assertAlmostEqual( 0.1 + 0.2, 0.3, 3)   

    c.https://docs.python.org/3/library/unittest.html#unittest.TestCase.assertAlmostEqual

3. Create another test called test_average_two that checks to make sure when passed [2, 15, 22, 9] returns something 4 decimals close to 12.0000

4. Try calling the average function with a list that has no items in it.  What happens?

    a.Instead of getting a zero division error we’d like to return math.nan.  At the top of Grades.py you’ll need to import math

    b.Change the average function to instead return math.nan if the list has no items.

    c.At the top of Assignment15_Test you’ll want to import math.
    
    d.Create a new test called test_average_returns_nan that tests that the average returns math.nan when average is passed a list with no items in it.

        i.You won’t be able to compare if they are equal.  Instead, you’ll want to use self.assertIs 

Congrats you should now have 5 tests that are passing.

Create a Median Function

1. Create a function in Grades called median, this will return the median value of a list.  The median value is the middle value when the numbers are sorted.  

    a.The median of [2, 5, 1] is 2.  When we order that list we get [1, 2, 5] and the middle value is 2.

    b.The median of [5, 2, 1, 3] is 2.5  When there are 2 middle numbers you average the 2 numbers.  Sorted we get [1, 2, 3, 5].  Since we have an even number of numbers we have 2 numbers in the middle ( 2 and 3 ).  We average those and return the value.

2. Write 2 tests in the test module.  One for each of the above examples in parts a and b. 

3. What happens when we call median with an empty list?

    a.Change the median function to raise a ValueError when the parameter passed in is an empty list.

    b.To raise a value error you can simply use the raise keyword raise ValueError

4. We need to write a test to make sure that the median raises a ValueError when passed an empty list.  Add the following to your new test function.

    with self.assertRaises(ValueError):
    result = Grades.median([])

5. Make sure you test your new exception by removing the raise ValueErrorand if statement to see if your test function reports a failed test.

Source_code:

![Image1Code1](https://github.com/NicholasJF/CS101L/blob/main/Assignment_13/Screen_Shots/Lab13codeGrades.PNG)
![Image2Cod2](https://github.com/NicholasJF/CS101L/blob/main/Assignment_13/Screen_Shots/Lab13codeUnittest.PNG)

The source code of Grades defines three functions.  The functions are a total, an average, and a median. The total consists of just a sum of the list. The average divides the sum by the length of the list. If the list is empty it returns math.nan, to do this we imported the math module at the top. For the mdeian function if the list is empty it raises a value error, if the length is even then the two medians will be averaged then returned. For the odd length list just the normal median will be returned. 
The source code for the Unittest runs through 8 tests. For the total function, we test that the list returns a correct total and that when the list is empty the list returns 0. For the average function, we test for two separate outputs with varying list lengths and that they output the correct info. The final test for the average function test that when the list is empty is will return math.nan. For the median function, we test for both an even and odd length list, that the correct median is outputted. For the final test, we test that an empty list will return a ValueError.

Output:

![Image3out1](https://github.com/NicholasJF/CS101L/blob/main/Assignment_13/Screen_Shots/Lab13out2.PNG)
![Image4out2](https://github.com/NicholasJF/CS101L/blob/main/Assignment_13/Screen_Shots/Lab13out1.PNG)

The first output shows the results of the rest when only 2 tests were finished. For the first output, the test for total with an empty list was changed to 1 to test if it was working. The incorrect test passed a failure showing the test is functioning. The output shows the result of the test when all tests pass. The second output shows all 8 tests working correctly. The second output also shows what would happen if the median function failed to raise a ValueError.