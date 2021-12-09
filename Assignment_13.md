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

6.Run Assignment15_Grades.  It should run all the tests and show you that there were zero errors.

7.
----------------------------------------------------------------------Ran 1 test in 0.008s
OK
>>> 
