This page describes capabilities of the Dynamo background 3D preview. 

The background 3D preview in Dynamo is created using the HelixToolkit. Specifically, we use a version of the HelixToolkit which uses SharpDX, a managed wrapper to DirectX.

###Supported Features###
- DirectX 10, all feature levels.
- DirectX 11, feature levels 11_0 and 11_1

###Remote Desktop###
Dynamo supports Remote Desktop using the [Windows Advanced Rasterization Driver (WARP)](https://msdn.microsoft.com/en-us/library/windows/desktop/gg615082(v=vs.85).aspx) driver. This driver, as implemented in the HelixTookit provides <strong>software rendering</strong> of the same feature level as the device on the machine into which you are remoting.

###Parallels###
Dynamo supports Windows running on Parallels on the Mac. As of this writing, Parallels supports DirectX 10. Some features, like line anti-aliasing are also unavailable on Dynamo on Parallels as of this writing.