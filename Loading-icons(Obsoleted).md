Please check out our [Developer Primer](https://primer2.dynamobim.org/1_developer_primer_intro/3_developing_for_dynamo/8-advanced-dynamo-node-customisation#adding-custom-icons-to-zero-touch-nodes) instead.

Consider the example of loading icon for &&(and).

1) Go to src\Resources\

2) Find folder with your Project (if it's not presented create it).

Note: Operators are generating directly in Dynamo. So, that's why, they don't have their own project. In this case we use by default DynamoCore.

![image](https://cloud.githubusercontent.com/assets/8158404/4421973/57b94140-4588-11e4-9be2-5341d0619d93.png)

3) Go to folder SmallIcons

4) Rename icon like `FunctionDescriptor.Name`.Small.png (e.g. and.Small.png)

5) Add to git like: $ git add C:/../Dynamo/scr/Resources/\*.png

6) Open Project DynamoIcons.

7) Choose appropriate file of resources and open it.

![image](https://cloud.githubusercontent.com/assets/8158404/4421997/85f38d04-4588-11e4-9f2c-6b218a46287f.png)


8) Drag and drop your image here.

![image](https://cloud.githubusercontent.com/assets/8158404/4422005/96af520e-4588-11e4-88ab-1c6ac2f41a13.png)


9) Got to properties and change Persistence from "Linked at compile time" to "Embedded in .resx".

10) Delete Resource folder.

11) Rebuild DynamoIcons.

12) Run Dynamo.