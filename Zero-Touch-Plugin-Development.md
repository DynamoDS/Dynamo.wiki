This page outlines the process of developing a custom Dynamo node in C# using the Zero Touch interface

# Basics

In most cases, C# static methods and Classes can be imported without modification. 

    namespace ZeroTouchExample
    {
        public class ZeroTouchExample
        {
            public static double MultByTwo(double a) 
            {
                return a * 2.0;
            }
        }
    }

foo bar baz