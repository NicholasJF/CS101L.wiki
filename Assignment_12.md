**Inheritance**

Turtle

We’re going to use the turtle module to draw on the screen a little.  Take a few minutes to get familiar with turtle.
Once you do the first turtle. forward(), you’ll notice it opens a new window that has the line you’ve just drawn.
Experiment with turning left and right, and drawing lines.  Keep in mind that when we are drawing a box or a circle, the direction of the turtle may not be at the angle we intend.  Some of the skills we’re going to need is are

    ●turtle.right( angle )

    ●turtle.forward( distance )

    ●turtle.circle( radius )

In some of the classes, we want to create a class that draws a filled shape.  In which case we need to use turtle.fillcolor(color), turtle.begin_fill(),and turtle.end_fill()

**Creating our super class**

Create a solution for the project and enter the following


class point(object):

    def __init__(self, x, y, color):

        self.x = x

        self.y = y

        self.color = color

    def draw(self):

        '''goes to loction and sets pen down as the color indicated'''

        turtle.penup()

        turtle.goto(self.x, self.y)

        turtle.pendown()

        turtle.color(self.color)

        turtle.setheading(0)

        self.draw_action()

    def draw_action(self):

        '''places a dot'''

        turtle.dot()


**The Box Subclass**

In your solution create a new class called Box that inherits from PointNow create an __init__ method that has parameters; self, x1, y1, width, height, color. Since we are inherited from point, we can have the superclass set up our instance by calling super().__init__(x1, y1, color).
After that in the init you want to set the width and height for the self instance. Test your new class in the shell. Make sure you can access the attributes for the class.

Now create a draw_action method for how to draw the box.

def draw_action(self):

    """Draws a box """


Remember to draw the box, the turtle will already be heading to the right.  So you should move forward by the width for the instance, turn right by 90 degrees, then move forward by the height, turn right by 90 degrees again, draw a line for the width, turn right again and draw a line for the length of the height.

We didn’t create a draw() method for our object.  When we call draw() it can’t find draw in our box class, so it checks for draw in our superclass ( point ).  It calls draw in the super class which draws our specific draw_action method in Box.  Again, the super class did some of the work setting our turtle object up to draw consistently and all we had to do in draw_action was to draw the box.

**Create BoxFilled class**

Create another class in the solution called BoxFilled that inherits from Box. Then create an init method that takes x1, y1, width, height, color, and fillcolor as parameters.Call super().__init__() method. Remember we are inheriting from Box this time so pass it the values that Box needs to be instantiated. ( we don't’ have to pass self to the super init )

Now create a draw_action method for the BoxFilledclass.  We already know how to draw a box and have that code in our Box class.  So instead of repeating that code, we’ll call our box class as shown below Box.
draw_action(self)

**Creating a Circle class**

Create a Circle class that inherits from the Point class.  The init parameters will be x1, y1, radius, and color.  Make sure you call the init for the superclass. You’ll have to save the radius. In the draw_action called turtle. circle() and pass the radius to draw a circle.

**Creating a CircleFilled class**

Create a CircleFilled class that inherits from the Circle class.  The init parameters will be x1, y1, radius, color and fill color.  Use the same tactics we learned from earlier to only save the new fill color in the instance and test your results. In the draw action, you should call the Circle draw_action method as we did with BoxFilled, but call fillcolor, begin_fill first, and then end_fill afterward.

Source_code:

![Image1Code1](https://github.com/NicholasJF/CS101L/blob/main/Assignment_12/Screen_Shots/Lab12code1.PNG)
![Image2Code2](https://github.com/NicholasJF/CS101L/blob/main/Assignment_12/Screen_Shots/Lab12code2.PNG)

First The turtle module was imported for later use. Next, the point class was created,  it takes self, x, y, and color as parameters. Using the turtle module it goes to the x and y coordinates and places a dot. The next class defined was box class, it took parameters self, x1, y1, width, height, and color. The class inherited the parameters from the point class for __init__, done with super.  Using a for loop and turtle.forward() and turtle.right() the first forward is the width and the second is the height. After that, the next class was boxfilled. It inherited all parameters except fillcolor from box __init__. Turtle.color was set to the base color and the fill color. Using begin_fill and end_fill with box's draw_action in between it creates a filled box. The second to last class created was circle. circle inherited the parameters from point __init__ with the exception of radius. Using turtle.circle with the radius passed through it to create the circle. The final class is circlefilled. It has all the parameters of circle with the exception on fillcolor. It inherited the parameter from circle __init__. Turtle.color was set to the base color and the fill color. Next in the method draw_action using begin_fill and end_fill with circle's draw_action in between it creates a filled circle. The main code consists of running through each class as an example.

Output:

![Image3Out1](https://github.com/NicholasJF/CS101L/blob/main/Assignment_12/Screen_Shots/Lab12out1.PNG)

The output is an example gotten by running through each class. This shows the point, box, box filled, circle, and circle filled.
