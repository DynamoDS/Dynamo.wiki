# Introduction

This document lists issues we detected related to compatibility between Iron Python 2.7 and CPython 3.8 (via Python NET) engines. Next to each issue we provide a status of it:

- Fixed: The issue has been fixed. Either a release version is specified or it can be tested with our latest daily build.
- Planned: The issue is either being worked on or is planned for a future release.
- Not planned: The issue has been noted but has not been considered to be worked on.

We ask the community to provide feedback about these or other issues we might have overlooked.

Migrations from version 2 to 3 are purposely left out from this document, as they will be handled by a Migration Assistant which is currently in development. Documentation about it will be added later. 

# Issues

## Python primitives are not .NET objects (Not planned)
Iron Python supports doing these kind of things:
```python
x = 1
x.ToString()
```
That works because for Iron Python `x` is actually a variable in .NET, which happens to have a type that implements `ToString` as expected.

The previous does not work for native Python, because the Python type `int` does not have a `ToString` function. However, in Python you could achieve the same by doing this:
```python
x = 1
str(x)
```

## Certain types cannot be returned from a Python node (Planned 2.8)
An easy repro of the issue would be to use the following code in a Python node, with the `CPython3` engine:
```python
s = { 'hello', 'world' }
OUT = s
```
The previous tried to return a Python `set` from a Python node. That type is not currently supported, and will also lead to a crash due to a bug. Support for Python types is being improved and the crash bug will be fixed soon.

## TypeError: No method matches given arguments (WIP and Planned 2.8)
This is an error that might be seen from a .NET function call that receives Python types as arguments. One example that reproduced this in Dynamo 2.7 is:
```python
import clr
clr.AddReference('ProtoGeometry')
from Autodesk.DesignScript.Geometry import *

point = Point.ByCoordinates(0,0,0)
```
In this case, the issue was caused by an inability of Python.NET to determine the overload of `Point.ByCoordinates` to be called, when it should have been `Point.ByCoordinates(double x, double y, double z)`. Event though the arguments of type Python `int` with values of `0` could be converted to Python `float` with values of `0.0`, Python.NET did not attempt this and failed with the message in the title.

This specific problem for `int` to `float` conversions was fixed and will be released in 2.8. Unfortunately the message is quite generic and might describe other failed conversions or scenarios where the method was not found due to being misspelled, for instance. If you run into this, please reach out to us with a detailed repro of the issue.
