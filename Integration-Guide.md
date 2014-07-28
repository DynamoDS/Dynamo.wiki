This page outlines how to get Dynamo to work with other software - if that’s of interest - fantastic, read on. 

### Notes to the reader

The aim is that this document and its examples are self contained. You’ll need to have played with Dynamo a bit, either the standalone version, or the Revit version, and be familiar with some programming, nothing too arduous though. Until we've had a bunch of people use the document, we expect it'll have bugs. If you have questions, please [get in touch](http://dynamobim.org/forums/forum/dyn/) and we'll fold the answers in here. For extra kudos, feel free to send us a pull request with suggested improvements

Dynamo is a work in progress. We’re still improving how it works on a regular basis. This will break things from time to time. That said there are a number of folks build tools on top of it already, so there’s no need to wait. If you like, drop us a note and we’ll try and keep in touch before we do anything that causes you to need to do some work. The good news is that this state means that if there are things that don’t work for you we can, and will, look at changing Dynamo to make them better.

### How to use this document

We want integrating with Dynamo to be a bit like buying sweets in a pick-and-mix shop. You only pay for what you take. Along this line there are a number of different ways of integrating, each offering more functionality, a tighter level of integration but needing a bit more work.

1. Import/Export
2. Zero Touch Import
3. .NET interop with support utils
4. Subclass Dynamo Application
5. Fork Dynamo

## 1. Import/Export

_When to use: Use Import/Export when you need to get geometry into and out of Dynamo, but don’t need to add new functionality or change the way Dynamo works_

Dynamo can import and export geometry as a SAT file. Simply create your geometry and select File, Export as SAT.
You can then import this file into another application.

Below shows an example of what this looks like.

**[TODO(lukechurch): Add UI screenshot]**

## 2. Zero Touch Import ##

Dynamo can import and use .NET libraries with minimal modification and automatically present them as nodes. This is the easiest way of getting started with building an integration. 

[This document](https://github.com/DynamoDS/Dynamo/wiki/Zero-Touch-Plugin-Development) gives an introduction to this process. Please head there and return here when you’re done.

***

Welcome back. By now you know how to go about writing some C# and have it appear as nodes in Dynamo. We use this mechanism for handling all our nodes in Dynamo. 

If you’re writing some simple libraries, that all you’ll need to know. It’ll just work, however, larger applications often need a little more support. Starting with object life cycles.

### Object life cycles, `IDisposable`

_When to use: When you need you have object that have state that needs to be cleaned up_

Object life cycles are often used to describe the way in which objects are constructed. Lets use the example of building a toy 2D geometry library for WPF. 

**[TODO(lukechurch): Add Ref to WPF sample project]**

We could start off by building ourselves a very simple 2D point class that started a UI window and displayed a point-hog at its location.

We could do this simply with a static method

`private static List<Hog> HogList;`

`Hog HogByPoint(double x, double y) `
`{`
	`EnsureVisible();`
	`HogList.add(New Hog(x, y));`
`}`

All good. And we can now use this in Dynamo as you can see. 

**[TODO(lukechurch): Screenshot]**

However, there’s a bit of a problem. If we remove the node, the hog doesn’t disappear.

We can fix this by implementing the Dispose method

`class Hog : IDisposable`
`{`
	`public void Dispose()`
	`{`
		`HogList.RemoveElement(this);`
	`}`
`}`

The Dynamo engine contains a fast, ref-counting garbage collector. When geometry is no longer available (e.g. because the node that created it has been deleted), the garbage collector detects this and calls Dispose on it immediately.

This is different to .NET’s garbage collector. The Dynamo garbage collector is deterministic. It will call Dispose on all object no later than the end of the end of the current execution cycle.

By contrast the .NET GC cleans memory when there is a need to do so, caused by e.g. a shortness of available memory (this is a gross simplification of a fascinating but complicated problem – see [TODO(lukechurch) REF] for more). 

There is a strict ordering here. Dynamo’s garbage collector will always do its collection first. The only time when the Dynamo dispose call may not get called is on application exit, or because of a crash.

So we now have an object life cycle:

1 – Object is created by a factory call
2 – Object is used 
3 – Dynamo calls Dispose (if the IDisposable Interface is implemented)
4 – At some point later, .NET’s garbage collector will delete the object if the target application is holding no further references to it

### Errors
If the application experiences an error, the exception is marshalled back into Dynamo and displayed on the node that caused it, see for example the below:

**[TODO(lukechurch): Screenshot of error display]**


 