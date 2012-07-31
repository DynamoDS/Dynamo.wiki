##Analysis Results by Selection
###Description
An element which allows you to select an analysis result object from the document and reference it in Dynamo.



###Output
  * **ar** (*Element*) - Analysis Results referenced by this operation.


##Curve By Points
###Description
doc.FamilyCreate.NewCurveByPoints

###Inputs
  * **refPts** (*object*) - List of reference points

###Output
  * **curve** (*object*) - Curve from ref points


##CurveElement Reference
###Description
CurveyPoints.GeometryCurve.Reference

###Inputs
  * **curve** (*object*) - CurveByPoints

###Output
  * **curveRef** (*object*) - Reference


##Extract Solar Radiation Value
###Description
Create an element for extracting and computing the average solar radiation value based on a csv file.

###Inputs
  * **raw** (*string*) - The solar radiation data file

###Output
  * **data** (*double*) - The solar radiation computed data


##Family Instance Creator
###Description
An element which allows you to create family instances.

###Inputs
  * **xyz** (*object*) - xyz

###Output
  * **fi** (*FamilyInstance*) - Family instances created by this operation.


##Family Instance Parameter Evaluation
###Description
An element which allows you to modify parameters on family instances.



###Output
  * None


##Family Instance Parameter Selector
###Description
Given a family instance, allows the user to select a paramter as a string.

###Inputs
  * **f** (*Element*) - Family Symbol or Instance

###Output
  * **** (*string*) - Parameter Name


##Family Instance by Selection
###Description
An element which allows you to select a family instance from the document and reference it in Dynamo.



###Output
  * **XYZ** (*XYZ*) - XYZ


##Family Type Selector
###Description
An element which allows you to select a Family Type from a drop down list.



###Output
  * **** (*FamilySymbol*) - Family type


##Get Instance Parameter
###Description
Fetches the value of a parameter of a Family Instance.



###Output
  * **val** (*object*) - Parameter value.


##Instance Parameter Mapper
###Description
An element which maps the parameters of a Family Type.



###Output
  * None


##Line
###Description
An element which creates a geometric line.

###Inputs
  * **start** (*XYZ*) - Start XYZ
  * **end** (*XYZ*) - End XYZ

###Output
  * **line** (*Line*) - Line


##Line Vector 
###Description
An element which returns a line in the direction of an XYZ normal.



###Output
  * **C** (*CurveElement*) - Curve


##Loft Form
###Description
Creates a new loft form <doc.FamilyCreate.NewLoftForm>

###Inputs
  * **refListList** (*object*) - ReferenceArrayArray

###Output
  * **form** (*object*) - Loft Form


##Model Curve
###Description
An element which creates a model curve.



###Output
  * **mc** (*ModelCurve*) - ModelCurve


##Planar Curve By Points
###Description
Node to create a planar model curve.

###Inputs
  * **pts** (*object*) - The points from which to create the curve

###Output
  * **cv** (*ModelNurbSpline*) - The curve(s) by points created by this operation.


##Plane
###Description
An element which creates a geometric plane.



###Output
  * **P** (*Plane*) - Plane


##Reference Point
###Description
An element which creates a reference point.



###Output
  * **pt** (*ReferencePoint*) - The Reference Point(s) created from this operation.


##Reference Point Distance
###Description
An element which measures a distance between point(s).



###Output
  * **dist** (*double*) - Distance between points.


##Reference Point On Edge
###Description
Create an element which owns a reference point on a selected edge.

###Inputs
  * **curve** (*Element*) - ModelCurve

###Output
  * **pt** (*ReferencePoint*) - PointOnEdge


##Reference Point On Face
###Description
Create an element which owns a reference point on a selected face.

###Inputs
  * **face** (*Reference*) - ModelFace

###Output
  * **pt** (*ReferencePoint*) - PointOnFace


##Set Instance Parameter
###Description
An element which allows you to modify parameters on family instances.



###Output
  * **fi** (*object*) - Modified family instance.


##Sketch Plane
###Description
An element which creates a geometric sketch plane.



###Output
  * **SP** (*dynSketchPlane*) - SketchPlane


##Transaction
###Description
Executes Expression inside of a Revit API transaction



###Output
  * **result** (*object*) - Result of the expression.


##UV
###Description
An element which creates a UV from two double values.

###Inputs
  * **U** (*double*) - U
  * **V** (*double*) - V

###Output
  * **uv** (*UV*) - UV


##XYZ
###Description
An element which creates an XYZ from three double values.

###Inputs
  * **X** (*double*) - X
  * **Y** (*double*) - Y
  * **Z** (*double*) - Z

###Output
  * **xyz** (*XYZ*) - XYZ


##XYZ Array Along Curve
###Description
An element which creates an array of XYZs along a curve.

###Inputs
  * **curve** (*CurveElement*) - Curve
  * **count** (*double*) - Number
  * **x0** (*double*) - Starting Coordinate

###Output
  * **XYZs** (*XYZ*) - List of XYZs in the array


##XYZ Grid
###Description
An element which creates a grid of reference points.

###Inputs
  * **x0** (*double*) - Starting X Coordinate
  * **y0** (*double*) - Starting Y Coordinate
  * **z0** (*double*) - Starting Z Coordinate

###Output
  * **XYZs** (*XYZ*) - List of XYZs in the grid
