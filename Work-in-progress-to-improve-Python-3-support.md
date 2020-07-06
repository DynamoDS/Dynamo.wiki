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

