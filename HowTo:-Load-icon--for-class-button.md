Consider the example of loading icon for Excel.

1) Go to src\Resources\

2) Find folder with your Project (if it's not presented create it).
Note: name of folder is equal to . resx file, so it's easy to find appropriate file of resources.

![image](https://cloud.githubusercontent.com/assets/8158404/4407007/f6930980-44c6-11e4-88aa-522e26af7816.png)

3) Go to folder SmallIcons

![image](https://cloud.githubusercontent.com/assets/8158404/4407018/0d2a23cc-44c7-11e4-940e-412c0d790d68.png)

4) Rename icon like NameOfClass.Small.png (Excel.Small.png)

![image](https://cloud.githubusercontent.com/assets/8158404/4407045/524a5d64-44c7-11e4-8139-09040de6c6ed.png)

5) Add to git like: $ git add C:/../Dynamo/scr/Resources/\*.png

6) Open Project DynamoIcons.

![image](https://cloud.githubusercontent.com/assets/8158404/4407069/7d72c026-44c7-11e4-8a64-ca97f24f158e.png)

7) Choose appropriate file of resources and open it.

![image](https://cloud.githubusercontent.com/assets/8158404/4407083/8d4d2004-44c7-11e4-9ea4-c40dc50648f1.png)

8) Drag and drop your image here.

![image](https://cloud.githubusercontent.com/assets/8158404/4407090/9b7ae332-44c7-11e4-9e94-108cdc6f902d.png)

9) Got to properties and change Persistence from "Linked at compile time" to "Embedded in .resx".

![image](https://cloud.githubusercontent.com/assets/8158404/4407097/ab8d7e88-44c7-11e4-9ce5-52792d808788.png)

10) Delete Resource folder.

![image](https://cloud.githubusercontent.com/assets/8158404/4407102/bacaefac-44c7-11e4-842e-8bea05057d4b.png)

11) Rebuild DynamoIcons.

![image](https://cloud.githubusercontent.com/assets/8158404/4407117/d0f461fa-44c7-11e4-86f7-50103745c88c.png)

12) Run Dynamo.
