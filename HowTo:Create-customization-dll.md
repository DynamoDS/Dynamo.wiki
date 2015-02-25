In this article we look through process of creation customization dll.
Let's imagine you have dll, that contains next structure:

    namespace Namespace
    {
      public class Class
      {
        public Class()
        {
        }

        public Class(string str)
        {
        }

        public Class(int i, string str)
        {
        }

        private string query;
        public string Query
        {
            set { value = query; }
            get { return query; }
        }

        public void Action(string str)
        {
            Query = str;
        }
      }
    }
1) Add resource file

![image](https://cloud.githubusercontent.com/assets/8158404/6371664/8e13ce0e-bd06-11e4-8fec-3bf7dff62484.png)

![image](https://cloud.githubusercontent.com/assets/8158404/6371680/ac392302-bd06-11e4-81d4-930fe2fab747.png)

2) Add icons to resource file.
About giving icon name you can read [here](https://github.com/DynamoDS/Dynamo/wiki/HowTo:-Load-icon-for-method-button).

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

7) Rebuild project. In output folder you would find customization dll.

![image](https://cloud.githubusercontent.com/assets/8158404/6372029/b81bfce6-bd09-11e4-862d-96ae04712feb.png)

Keep this dll in the same folder as your main dll.

8) Import your main dll in Dynamo.

![image](https://cloud.githubusercontent.com/assets/8158404/6372084/11f062ca-bd0a-11e4-88be-9d063338f960.png)

9) And you get result:

![image](https://cloud.githubusercontent.com/assets/8158404/6372122/579a3134-bd0a-11e4-9368-6c3ec4de4b4f.png)


