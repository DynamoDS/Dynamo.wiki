# Daily builds versus Stable builds
It is a tradition that the Dynamo at Autodesk team keeps up a fast pace of iteration by releasing both daily builds per commit, and also stable release builds after our system testing and release cycle. Our team would love to restart the daily and stable builds so that users can control where DynamoCore is extracted on their disk locally, so users can have confidence utilizing it, without impacting Dynamo for other ADSK products. There are a few natural candidates for this purpose, including .nupkg, .zip file, or a dedicated installer where users can choose install path or other options. 

Given our goal of getting users our latest code in the most simple way possible we have decided to deliver a .zip file containing the DynamoCore binaries and Dynamo Sandbox that can be used without Revit (with some constraints).

# Dynamo Zip builds
## Definition and Source
The DynamoCoreRuntime zip build is a snapshot of DynamoCore binaries which is made during our automated builds. 

You should be able to launch DynamoSandbox.exe in the extracted folder to use Dynamo with minimal setup.

## Required components
### Microsoft DirectX which is also available publicly in our Dynamo Github Repo (link)

### Microsoft Visual C++ 2015 Redistributable (link)

### Optional components
Geometry Library ( It will only be available with particular Autodesk modeling tools like Revit, Civil 3D, Advanced Steel, etc)

# Troubleshooting
If you are missing any of the required components, you may encounter problems using Dynamo, and certain parts of the UI may fail to load.

Using the following screenshot as an example, unzipping our build on a clean Windows 10 VM without GPU, the machine is missing both required components. This is indicated in the Dynamo Console.

AEC Compute > Dynamo Builds > image2019-2-21_17-18-48.png

Installing DirectX
Please follow the Microsoft instructions here to check if you have DirectX installed already. If not, you can open DXSETUP.exe in our Dynamo Github Repo (link). Once you see the dialog below, feel free to hit next to install DirectX to the default location.

AEC Compute > Dynamo Builds > image2019-2-22_14-27-34.png

Installing Microsoft Visual C++ 2015 Redistributable
Please follow the Microsoft instructions to download latest here. Then you should be able to run the installer named vc_redist.x64.exe in your browser download location. Once you see the dialog below, feel free to click install to put this component in the default location.

AEC Compute > Dynamo Builds > image2019-2-22_14-43-15.png



After installing both required components from the link above, re-launch DynamoSandbox.exe, you should see the following result:

AEC Compute > Dynamo Builds > image2019-2-21_17-51-54.png

Missing 3d graphics. 

You may also run into graphics issues running sandbox for the fist time, you can follow the standard graphics issues FAQ here:

https://github.com/DynamoDS/Dynamo/wiki/Dynamo-FAQ

In general you will likely need to force high performance GPU mode for your graphics card when using the DynamoSandbox.exe

Image result for high performance nvidia control panel

# Dynamo Builds Location
Stable Releases

https://dynamobim.org/download/

https://github.com/DynamoDS/Dynamo/releases

Daily Builds and Stable Releases
http://dynamobuilds.com/