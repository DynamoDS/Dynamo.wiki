### DynamoCoreWPF
Many WPF controls which are no longer used are removed.
In general, the WPF controls in DynamoCoreWPF should not be included in the DynamoCore API.
As the Dynamo UI changes controls may be modified or removed if required.

### LibG
* New method `PolyCurve.ByGroupedCurves`: Make one or more polycurves by grouping connected curves
* New method `PolyCurve.ByThickeningCurveNormal`: Make PolyCurve by thickening a curve along a plane specified by the input normal. Replaces `PolyCurve.ByThickeningCurve` now deprecated. 

### New Python Engine APIs
New APIs have been added to the following namespace Dynamo.PythonServices in the DynamoServices assembly

#### Some of the highlights:
* IronPython2 evaluator is no longer delivered as part of Dynamo. It is however available as a package on https://www.dynamopackages.com  
* Available python engines will be queryable through Dynamo.PythonServices.PythonEngineManager.Instance.AvailableEngines
* API users can interact with each available python engine through the Dynamo.PythonServices.PythonEngine class.

### BinaryChanges in DynamoCoreRuntime zip
removed binaries:
```
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\CefSharp.BrowserSubprocess.Core.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\CefSharp.Core.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\CefSharp.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\CefSharp.Wpf.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\chrome_elf.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\d3dcompiler_47.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\DSIronPython.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\IronPython.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\IronPython.Modules.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\IronPython.SQLite.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\IronPython.Wpf.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\IronPythonExtension.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\libcef.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\libEGL.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\libGLESv2.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\LibraryViewExtension.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\Microsoft.Dynamic.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\Microsoft.Scripting.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\Microsoft.Scripting.Metadata.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\widevinecdmadapter.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\libg_225_0_0\LibG.AsmPreloader.Managed.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\libg_225_0_0\LibG.AsmPreloader.Unmanaged.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\libg_225_0_0\LibG.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\libg_225_0_0\LibG.Managed.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\libg_225_0_0\LibG.ProtoInterface.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\libg_225_0_0\LibGCore.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\libg_225_0_0\libiconv.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\libg_225_0_0\libintl.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\libg_226_0_0\LibG.AsmPreloader.Managed.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\libg_226_0_0\LibG.AsmPreloader.Unmanaged.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\libg_226_0_0\LibG.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\libg_226_0_0\LibG.Managed.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\libg_226_0_0\LibG.ProtoInterface.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\libg_226_0_0\LibGCore.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\libg_226_0_0\libiconv.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\libg_226_0_0\libintl.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\swiftshader\libEGL.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\swiftshader\libGLESv2.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\x64\CefSharp.BrowserSubprocess.Core.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\x64\CefSharp.Core.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\x64\CefSharp.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\x64\CefSharp.Wpf.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\x64\chrome_elf.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\x64\d3dcompiler_47.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\x64\libcef.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\x64\libEGL.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\x64\libGLESv2.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\x64\widevinecdmadapter.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\x64\swiftshader\libEGL.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\x64\swiftshader\libGLESv2.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\x86\CefSharp.BrowserSubprocess.Core.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\x86\CefSharp.Core.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\x86\CefSharp.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\x86\CefSharp.Wpf.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\x86\chrome_elf.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\x86\d3dcompiler_47.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\x86\libcef.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\x86\libEGL.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\x86\libGLESv2.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\x86\widevinecdmadapter.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\x86\swiftshader\libEGL.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\x86\swiftshader\libGLESv2.dll, Type: Assembly, ChangeType: Deleted, Description: N/A, Trace: N/A }
```
list does not include localized versions of binaries

added binaries:
```
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\ForgeUnits.dll, Type: Assembly, ChangeType: New, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\ForgeUnitsCLR.dll, Type: Assembly, ChangeType: New, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\LibraryViewExtensionMSWebBrowser.dll, Type: Assembly, ChangeType: New, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\Microsoft.Diagnostics.Runtime.dll, Type: Assembly, ChangeType: New, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\PackageDetailsViewExtension.dll, Type: Assembly, ChangeType: New, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\System.Buffers.dll, Type: Assembly, ChangeType: New, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\System.Memory.dll, Type: Assembly, ChangeType: New, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\System.Numerics.Vectors.dll, Type: Assembly, ChangeType: New, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\System.Runtime.CompilerServices.Unsafe.dll, Type: Assembly, ChangeType: New, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\libg_228_0_0\LibG.AsmPreloader.Managed.dll, Type: Assembly, ChangeType: New, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\libg_228_0_0\LibG.AsmPreloader.Unmanaged.dll, Type: Assembly, ChangeType: New, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\libg_228_0_0\LibG.dll, Type: Assembly, ChangeType: New, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\libg_228_0_0\LibG.Managed.dll, Type: Assembly, ChangeType: New, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\libg_228_0_0\LibG.ProtoInterface.dll, Type: Assembly, ChangeType: New, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\libg_228_0_0\LibGCore.dll, Type: Assembly, ChangeType: New, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\libg_228_0_0\libiconv.dll, Type: Assembly, ChangeType: New, Description: N/A, Trace: N/A }
{ Name: \DynamoVisualProgramming.DynamoCoreRuntime\lib\MASK\libg_228_0_0\libintl.dll, Type: Assembly, ChangeType: New, Description: N/A, Trace: N/A }
```
list does not include localized versions of binaries
