In this article we describe how to add icons to a Zero Touch node library.

This article is based on the `PeriodicUpdateExample` class in the [Dynamo Samples](https://github.com/DynamoDS/DynamoSamples/blob/master/src/SampleLibraryZeroTouch/Examples/PeriodicUpdateExample.cs) repository.

1. Add resource file  
![image](https://cloud.githubusercontent.com/assets/8158404/6371664/8e13ce0e-bd06-11e4-8fec-3bf7dff62484.png)
![image](https://cloud.githubusercontent.com/assets/8158404/6371680/ac392302-bd06-11e4-81d4-930fe2fab747.png)  
I've named the new resources file `SampleLibraryZeroTouchImages.resx` where `SampleLibraryZeroTouch` is the name of my assembly.  

2. Add a `Resources` folder to your project directory. This folder will contain the images to be imported as resources into our project. 
* Add two images to the resources folder:
  * `SampleLibraryZeroTouch.Examples.PeriodicUpdateExample.PointField.Small.png` is a 32px x 32px image which will be the icon used in the library view.
  * `SampleLibraryZeroTouch.Examples.PeriodicUpdateExample.PointField.Large.png` is a 128px x 128px image which will be used in the help bubble.
  * _NOTE: Image names must mirror the full name of the class, including the namespace._  

* Before we add images to our project let's rename them properly. Image name should follow the following structure: ```Namespace.Class.Class.Small.png``` where "Namespace" is the actual name of the Namespace (see above). "Class" is the actual name of the public class and finally "Class" is the name of the class. Last step is to dedicate the image to be "Small" (image used in the drop down menu) or "Large" (image used for the slide out Tool Tip menu) and give it file extension *.png. For clarity imagine that we have this Namespace and Class structure in our file:

![](http://archi-lab.net/wp-content/uploads/2015/08/fileName.jpg)

This would be our file name for Large and Small images: 

![](http://archi-lab.net/wp-content/uploads/2015/08/fileName1.jpg)

* Before we drag and drop them into our Resource File, let's make sure that we disable the "strong typing" in our Resource file, because it will change our resource images names if we leave it on, causing our efforts to fail without warning. All you have to do is remove anything in the Custom Tool box:

![](http://archi-lab.net/wp-content/uploads/2015/08/resource1.jpg)

We are doing this to prevent this custom tool from overriding our resource names. It might try to change resource images names containing "." (periods) in it to "_" (underscores) which effectively kills our attempts here. Please verify before Building that your names have periods separating class names rather than underscores. 

* Now, let's drag and drop our images into the Resource File:

![](http://archi-lab.net/wp-content/uploads/2015/08/Capture2.jpg)

* Next thing we do is select the resource images, and change their "Persistence" to ```Embedded in rsx```

![](http://archi-lab.net/wp-content/uploads/2015/08/images22.jpg)

Here's what the Resources will look like for the Sample post in here:

![image](https://cloud.githubusercontent.com/assets/8158404/6371715/fe1225fc-bd06-11e4-963a-3848dedff532.png)

3) Open .csproj file

4) Uncomment BeforeBuild and AfterBuild parts.

5) Add next code under `<Target Name="BeforeBuild">`:

`<GetReferenceAssemblyPaths TargetFrameworkMoniker=".NETFramework, Version=v2.0">`

`<Output TaskParameter="FullFrameworkReferenceAssemblyPaths" PropertyName="FrameworkAssembliesPath" />`

`</GetReferenceAssemblyPaths>`

6) After `</GetReferenceAssemblyPaths>` you may write all resources, those you want to be included in customization dll. OutputAssembly must be like: NameOfDll.customization.dll.

e.g. 

`<GenerateResource UseSourcePath="true" Sources="$(ProjectDir)DLLImages.resx" OutputResources="$(ProjectDir)DLLImages.resources" References="$(FrameworkAssembliesPath)System.Drawing.dll" />`

`<AL TargetType="library" EmbedResources="$(ProjectDir)DLLImages.resources" OutputAssembly="$(OutDir)DLL.customization.dll" />`

In the end you have to have such .csproj file:

`<Target Name="BeforeBuild">`

`<GetReferenceAssemblyPaths TargetFrameworkMoniker=".NETFramework, Version=v2.0">`

`<Output TaskParameter="FullFrameworkReferenceAssemblyPaths" PropertyName="FrameworkAssembliesPath" />`

`</GetReferenceAssemblyPaths>`

`<GenerateResource UseSourcePath="true" Sources="$(ProjectDir)DLLImages.resx" OutputResources="$(ProjectDir)DLLImages.resources" References="$(FrameworkAssembliesPath)System.Drawing.dll" />`

`<AL TargetType="library" EmbedResources="$(ProjectDir)DLLImages.resources" OutputAssembly="$(OutDir)DLL.customization.dll" />`

`</Target>`

Now, this is important. Since my project name is different than one used here (mine is BumblebeeUI while here DLL is used) so will my edits look a little different. However, the end goal is to create a customization.dll file that applies to your project. In my case the target name is bumblebeeUI.customization.dll so here's what an alternative edits might look like:

![](http://archi-lab.net/wp-content/uploads/2015/08/csprojectFile.jpg)

7) Rebuild project. In output folder you would find *.customization.dll file.

![image](https://cloud.githubusercontent.com/assets/8158404/6372029/b81bfce6-bd09-11e4-862d-96ae04712feb.png)

Keep this dll in the same folder as your main dll. That will most likely be in the packages\yourPackageName\bin\

8) Import your main dll in Dynamo. You can also just add it to Package via Package Manager when its ready for distribution and that will place it in the folder for you.

![image](https://cloud.githubusercontent.com/assets/8158404/6372084/11f062ca-bd0a-11e4-88be-9d063338f960.png)

9) And you get result:

![image](https://cloud.githubusercontent.com/assets/8158404/6372122/579a3134-bd0a-11e4-9368-6c3ec4de4b4f.png)

Alternative result using Bumblebee:

![](http://archi-lab.net/wp-content/uploads/2015/08/resultImage.jpg)

Note: Image size for small image should be 32x32 pixels while the large image size works best with 128x128 pixels.