##Analysis Results by Selection
###Description
Select an analysis result object from the document.



###Output
  * **ar** (*Element*) - Analysis Results referenced by this operation.


##Curve By Points
###Description
doc.FamilyCreate.NewCurveByPoints

###Inputs
  * **refPts** (*object*) - List of reference points

###Output
  * **curve** (*object*) - Curve from ref points


##Curve Element Reference
###Description
Takes in a Model Curve or Geometry Curve, returns a Curve References

###Inputs
  * **curve** (*object*) - Model Curve Element

###Output
  * **curveRef** (*object*) - Curve Reference


##Curves from Family
###Description
An element which allows you to extract curves from family instances.

###Inputs
  * **fi** (*object*) - family instance

###Output
  * **curves** (*Curve*) - Curves extracted by this operation.


##Divided Path
###Description
Divides curves or edges and makes a DividedPath.

###Inputs
  * **refs** (*CurveElement*) - Ref
  * **count** (*double*) - Number
  * **x0** (*double*) - Starting Coordinate

###Output
  * **dc ** (*DividedPath*) - the divided path element


##Divided Surface
###Description
An element which divides surfaces into patterns and faces

###Inputs
  * **face** (*Reference*) - Ref
  * **V** (*double*) - Spacing on face in U direction

###Output
  * **ds ** (*DividedPath*) - the divided surface element


##Domain
###Description
An element which returns the domain for a surface.

###Inputs
  * **face** (*double*) - Face

###Output
  * **dom** (*UV*) - Domain


##Element ID
###Description
Returns the ID of the given Element.

###Inputs
  * **e** (*Element*) - A Revit Element

###Output
  * **id** (*double*) - Element ID


##Extract Solar Radiation Value
###Description
Extracts and computs the average solar radiation value based on a CSV file.

###Inputs
  * **raw** (*string*) - The solar radiation data file

###Output
  * **data** (*double*) - The solar radiation computed data


##Family Instance By Level Creator
###Description
An element which allows you to create family instances.

###Inputs
  * **xyz** (*object*) - xyz

###Output
  * **fi** (*FamilyInstance*) - Family instances created by this operation.


##Family Instance Creator
###Description
Creates family instances at a given XYZ location.

###Inputs
  * **xyz** (*object*) - xyz

###Output
  * **fi** (*FamilyInstance*) - Family instances created by this operation.


##Family Instance Parameter Evaluation
###Description
Modifies parameters on family instances.



###Output
  * None


##Family Instance by Selection
###Description
Select a family instance from the document.



###Output
  * **XYZ** (*XYZ*) - XYZ


##Family Parameter Selector
###Description
Given a Family Instance or Symbol, allows the user to select a paramter as a string.

###Inputs
  * **f** (*Element*) - Family Symbol or Instance

###Output
  * **** (*string*) - Parameter Name


##Family Type Selector
###Description
Select a Family Type from a drop down list.



###Output
  * **** (*FamilySymbol*) - Family type


##Get Instance Parameter
###Description
Fetches the value of a parameter of a Family Instance.



###Output
  * **val** (*object*) - Parameter value.


##Get Type Parameter
###Description
Fetches the value of a parameter of a Family Type.



###Output
  * **val** (*object*) - Parameter value.


##Instance Parameter Mapper
###Description
Maps the parameters of a Family Type.



###Output
  * None


##Level
###Description
Creates a level datum.



###Output
  * **l** (*Level*) - Level


##Line
###Description
Creates a geometric line.

###Inputs
  * **start** (*XYZ*) - Start XYZ
  * **end** (*XYZ*) - End XYZ

###Output
  * **line** (*Line*) - Line


##Line Vector 
###Description
Creates a line in the direction of an XYZ normal.



###Output
  * **C** (*CurveElement*) - Curve


##Loft Form
###Description
Creates a new loft form <doc.FamilyCreate.NewLoftForm>

###Inputs
  * **refListList** (*object*) - ReferenceArrayArray
  * **surface?** (*object*) - Create a single surface or an extrusion if one loop

###Output
  * **form** (*object*) - Loft Form


##Model Curve
###Description
Creates a model curve.



###Output
  * **mc** (*ModelCurve*) - Model Curve


##Planar Nurb Spline
###Description
Node to create a planar model curve.

###Inputs
  * **pts** (*object*) - The points from which to create the nurbes curve

###Output
  * **cv** (*ModelNurbSpline*) - The nurbs spline model curve created by this operation.


##Plane
###Description
Creates a geometric plane.



###Output
  * **P** (*Plane*) - Plane


##Plane from Reference Point
###Description
Extracts one of the primary Reference Planes from a Reference Point.

###Inputs
  * **pt** (*object*) - The point to extract the plane from

###Output
  * **pl** (*Plane*) - Plane


##Reference Point
###Description
Creates a reference point.



###Output
  * **pt** (*ReferencePoint*) - The Reference Point(s) created from this operation.


##Reference Point By Normal
###Description
Creates an element which owns a reference point which is projected from a point by normal and distance.

###Inputs
  * **pt** (*object*) - The point to reference
  * **norm** (*object*) - The normal
  * **d** (*object*) - The offset distance

###Output
  * **pt** (*ReferencePoint*) - Point


##Reference Point Distance
###Description
Measures a distance between point(s).



###Output
  * **dist** (*double*) - Distance between points.


##Reference Point On Edge
###Description
Creates an element which owns a reference point on a selected edge.

###Inputs
  * **curve** (*Element*) - ModelCurve

###Output
  * **pt** (*ReferencePoint*) - PointOnEdge


##Reference Point On Face
###Description
Creates an element which owns a reference point on a selected face.

###Inputs
  * **face** (*Reference*) - ModelFace

###Output
  * **pt** (*ReferencePoint*) - PointOnFace


##Set Instance Parameter
###Description
Modifies a parameter on a family instance.



###Output
  * **fi** (*object*) - Modified family instance.


##Set Type Parameter
###Description
Modifies a parameter on a family type.



###Output
  * **ft** (*object*) - Modified family type.


##Sketch Plane
###Description
Creates a geometric sketch plane.



###Output
  * **SP** (*dynSketchPlane*) - SketchPlane


##Transaction
###Description
Executes Expression inside of a Revit API transaction



###Output
  * **result** (*object*) - Result of the expression.


##UV
###Description
Creates a UV from two double values.

###Inputs
  * **U** (*double*) - U
  * **V** (*double*) - V

###Output
  * **uv** (*UV*) - UV


##XYZ
###Description
Creates an XYZ from three numbers.

###Inputs
  * **X** (*double*) - X
  * **Y** (*double*) - Y
  * **Z** (*double*) - Z

###Output
  * **xyz** (*XYZ*) - XYZ


##XYZ -> X
###Description
Fetches the X value of the given XYZ

###Inputs
  * **xyz** (*XYZ*) - An XYZ

###Output
  * **X** (*double*) - X value of given XYZ


##XYZ -> Y
###Description
Fetches the Y value of the given XYZ

###Inputs
  * **xyz** (*XYZ*) - An XYZ

###Output
  * **Y** (*double*) - Y value of given XYZ


##XYZ -> Z
###Description
Fetches the Z value of the given XYZ

###Inputs
  * **xyz** (*XYZ*) - An XYZ

###Output
  * **Z** (*double*) - Z value of given XYZ


##XYZ Add
###Description
Adds the components of two XYZs.

###Inputs
  * **XYZa** (*XYZ*) - XYZ a
  * **XYZb** (*XYZ*) - XYZ b

###Output
  * **xyz** (*XYZ*) - XYZ


##XYZ Array Along Curve
###Description
Creates a list of XYZs along a curve.

###Inputs
  * **curve** (*CurveElement*) - Curve
  * **count** (*double*) - Number
  * **x0** (*double*) - Starting Coordinate

###Output
  * **XYZs** (*XYZ*) - List of XYZs in the array


##XYZ Grid
###Description
Creates a grid of XYZs.

###Inputs
  * **x0** (*double*) - Starting X Coordinate
  * **y0** (*double*) - Starting Y Coordinate
  * **z0** (*double*) - Starting Z Coordinate

###Output
  * **XYZs** (*XYZ*) - List of XYZs in the grid


##XYZ Scale
###Description
Multiplies each component of an XYZ by a number.

###Inputs
  * **XYZ** (*XYZ*) - XYZ

###Output
  * **xyz** (*XYZ*) - XYZ
