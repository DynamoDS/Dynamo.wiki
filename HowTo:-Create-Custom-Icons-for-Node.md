# Generate icon name?
Some cases:

- _General_: Namespace.Class.MethodName.Small.png

e.g. DSCore.Color.ByARGB.Small.png
- _NodeSearchElement_ (from folder Dynamo\bin\AnyCPU\Debug\nodes\): Namespace.Class.Small.png

e.g. DSIronPythonNode.PythonNode.Small.png
- _Builtin_: Method.Small.png

e.g. AllFalse.Small.png
- _Operators_ use not theirs' real name, because it can be like % or !=, so VS doesn't allow such names. Operators use `FunctionDescriptor.Name`.Small.png

e.g. add.Small.png
- _Overloaded methods_: Namespace.Class.MethodName.1st_par_type-2nd_par_type.Small.png

e.g.

Autodesk.DesignScript.Geometry.CoordinateSystem.ByOrigin.Point.Small.png
Autodesk.DesignScript.Geometry.CoordinateSystem.ByOrigin.double-double.Small.png

# Load icon?
Consider the example of loading icon for category Core, class View, method Watch3D.

1) Run Dynamo to ensure from which project came node.

2) Copy its' full name.

![image](https://cloud.githubusercontent.com/assets/8158404/4418844/f6b1c9cc-4563-11e4-82bd-8dc2bcfacfd1.png)

3) Go to Object Browser and find project, that creates this node.

Note: that is only needed to find out name of project, that creates this node.

![image](https://cloud.githubusercontent.com/assets/8158404/4418850/0fb12cce-4564-11e4-8a10-21761dfc402f.png)

4) Go to src\Resources\

5) Find folder with your Project (if it's not presented create it).

Note: name of folder is equal to . resx file, so it's easy to find appropriate file of resources.

![image](https://cloud.githubusercontent.com/assets/8158404/4418861/315ee988-4564-11e4-8db2-e85a799f9ef8.png)

6) Go to folder SmallIcons

![image](https://cloud.githubusercontent.com/assets/8158404/4418870/43abb8aa-4564-11e4-8a00-4d280a523972.png)

7) Rename icon like Namespace.Class.Method.Small.png (e.g. Dynamo.Nodes.Watch3D.Small.png)

![image](https://cloud.githubusercontent.com/assets/8158404/4418875/5a8ec90e-4564-11e4-843b-233ddeb303ea.png)

If method is overloaded e.g. Method(int a); Method(int a, double b)
then like that
Namespace.Class.Method.int .Small.png
Namespace.Class.Method.int-double.Small.png

8) Add to git like: `$ git add C:/../Dynamo/src/Resources/\*.png`

9) Open Project DynamoIcons.
![image](https://cloud.githubusercontent.com/assets/8158404/4418887/86f22f18-4564-11e4-9298-eb3c52d05aa2.png)

10) Choose appropriate file of resources and open it.

![image](https://cloud.githubusercontent.com/assets/8158404/4418893/9659416c-4564-11e4-8cf2-420076ce1357.png)

11) Drag and drop your image here.

![image](https://cloud.githubusercontent.com/assets/8158404/4418897/a8bdbf0e-4564-11e4-905e-1144df8de72c.png)

12) Got to properties and change Persistence from "Linked at compile time" to "Embedded in .resx".

![image](https://cloud.githubusercontent.com/assets/8158404/4418903/c11b7ab4-4564-11e4-8fbf-a149f9e2742e.png)

13) Delete Resource folder.

![image](https://cloud.githubusercontent.com/assets/8158404/4418910/d6dcd5f0-4564-11e4-8996-2849e95ee300.png)

14) Rebuild DynamoIcons.

![image](https://cloud.githubusercontent.com/assets/8158404/4418915/ed10c98a-4564-11e4-8ea9-3229e1347ea6.png)

15) Run Dynamo.

## **NB – Long namespaces!**
If you try to load node for another  assembly, pay attention to its' namespace.

E.g. Category Geometry, Class Arc, Method ByBestFitThroughPoints.

![image](https://cloud.githubusercontent.com/assets/8158404/4418932/1b27cd28-4565-11e4-9678-665797450dc9.png)


![image](https://cloud.githubusercontent.com/assets/8158404/4418943/29c02d26-4565-11e4-8fd6-d6f770e0ddff.png)

Namespace is quite long. So, right name for icon will be: 

Autodesk.DesignScript.Geometry.Arc.ByBestFitThroughPoints.Small.png

## **NB – Overridden methods!**

![image](https://cloud.githubusercontent.com/assets/8158404/4418958/477f2c22-4565-11e4-8ce2-333c6f7bab87.png)

Overridden methods have at the right side incoming parameters.

Name icons in this way:

Autodesk.DesignScript.Geometry.CoordinateSystem.ByOrigin.Point.Small.png

Autodesk.DesignScript.Geometry.CoordinateSystem.ByOrigin.double-double.Small.png

Autodesk.DesignScript.Geometry.CoordinateSystem.ByOrigin.double-double-double.Small.png

If you have array in  incoming parameters,like that one: 

![image](https://cloud.githubusercontent.com/assets/8158404/4418973/686fd080-4565-11e4-81c7-a36dd7ed5658.png)

Use instead of [] - 1, [][] - 2, etc.

E.g. 

Autodesk.DesignScript.Geometry.BoundingBox.ByGeometry.Geometry.SmallIcon.png

Autodesk.DesignScript.Geometry.BoundingBox.ByGeometry.Geometry1.SmallIcon.png

## **NB – icons for tooltip!**

All the above is also suitable for tooltip's icon, except you should change SmallIcon to LargeIcon everywhere.


# More examples:

[Geometry.Point](https://github.com/DynamoDS/Dynamo/wiki/HowTo:-Loading-icons(example-Geomerty.Point))

[Operators](https://github.com/DynamoDS/Dynamo/wiki/HowTo:-Loading-icons(example-Operator))

Revit.
