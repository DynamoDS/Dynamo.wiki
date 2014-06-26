This page outlines the process of developing a custom Dynamo node in C# using the "Zero Touch" interface

An example Visual Studio 2012 project can be found here: [https://github.com/hlp/ZeroTouchEssentials](https://github.com/hlp/ZeroTouchEssentials)

# Basics

In most cases, C# static methods and Classes can be imported without modification. If your library only needs to call functions, and not construct new objects, this can be achieved very easily with static methods. When Dynamo loads your DLL, it will strip off the namespace of your classes, and expose all static methods as nodes. For instance, we can create a node that takes a single number and multiplies it by 2 as follows:

    namespace ZeroTouchExample
    {
        public class ZeroTouchExample
        {
            public static double MultByTwo(double inputNumber) 
            {
                return inputNumber * 2.0;
            }
        }
    }

A node will appear in the Dynamo menu called "MultByTwo" in the "ZeroTouchExample" category. It will have one input, called "inputNumber".

# Returning multiple values

Accepting multiple inputs into a node is easy: just specify multiple parameters to your C# function. Returning multiple values from a node requires slightly more work.

# Objects

Dynamo doesn't have a "new" keyword, so objects need to be constructed via static constructors. Dynamo uses the "By" prefix to indicate a static method is a constructor, and while this it is optional, it will help your library better fit into the existing Dynamo style.

    namespace ZeroTouchExample
    {
        public class MyLine
        {
            public static MyLine ByStartPointEndPoint(double x1, double y1, double x2, double y2)
            {

            }
        }
    }

# Using Dynamo geometry types

