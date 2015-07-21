### What
On this page you'll see an example using `Geometry.Point` of how to load a custom icon for a node.

### How
1) Go to src\Resources\

2) Find folder with your Project (if it's not presented create it).

![image](https://cloud.githubusercontent.com/assets/8158404/4473521/ef9dec80-4953-11e4-8b39-59973e08f653.png)

3) Go to folder SmallIcons

4) Rename icon like `ClassName`.Small.png (e.g. Point.Small.png)

5) Add to git like: $ git add C:/../Dynamo/scr/Resources/\*.png

6) Open Project DynamoIcons.

7) Choose appropriate file of resources and open it.

![image](https://cloud.githubusercontent.com/assets/8158404/4473527/0ad2dfec-4954-11e4-86a7-45c092d31eac.png)

8) Drag and drop your image here. 

![image](https://cloud.githubusercontent.com/assets/8158404/4473533/1aa14b66-4954-11e4-99bf-dd5223c6a99c.png)

9) Got to properties and change Persistence from "Linked at compile time" to "Embedded in .resx".

10) Delete Resource folder.

11) Rebuild DynamoIcons.

12) Run Dynamo.