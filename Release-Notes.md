
### 4.4.1

#### Enhancements
> * Updated the built-in DynamoMCP package from 0.8.4 to 0.8.5. Autodesk Assistant edits can now be undone one change at a time or a whole turn at once. [PR](https://github.com/DynamoDS/Dynamo/pull/17495)

#### Bug Fixes
> * Fixed saving a graph from Revit failing after Autodesk Assistant edits (DynamoMCP 0.8.5). [PR](https://github.com/DynamoDS/Dynamo/pull/17495)
> * Fixed Dynamo for Revit dropping missing nodes when saving a graph, and `Data.StringifyJSON` failing on Color and Location, when the host loads an older Newtonsoft.Json. [PR](https://github.com/DynamoDS/Dynamo/pull/17491)
> * Fixed profiling a graph after it has run, which made Revit create new elements instead of updating existing ones. [PR](https://github.com/DynamoDS/Dynamo/pull/17485)
> * Restored the pre-4.3.0 Escape behavior in Code Blocks: pressing Escape while editing a code block finishes the edit and saves the code. [PR](https://github.com/DynamoDS/Dynamo/pull/17489)
> * Fixed Dynamo started with `--NoNetworkMode` making outbound connections from the Home page training videos. [PR](https://github.com/DynamoDS/Dynamo/pull/17484)

### 4.4.0

#### Features
> * Added highlights for nodes the Autodesk Assistant places, changes or moves. Changed nodes glow and pulse briefly, then keep an AI badge until you acknowledge them (Esc while hovering, dragging or editing the node). Moved nodes get a fainter glow and no badge. The glow starts when the node comes into view, pauses while hovered, and composes with frozen, preview-off, error and warning states. [PR](https://github.com/DynamoDS/Dynamo/pull/17415), [PR](https://github.com/DynamoDS/Dynamo/pull/17422), [PR](https://github.com/DynamoDS/Dynamo/pull/17434), [PR](https://github.com/DynamoDS/Dynamo/pull/17437), [PR](https://github.com/DynamoDS/Dynamo/pull/17442), [PR](https://github.com/DynamoDS/Dynamo/pull/17427), [PR](https://github.com/DynamoDS/Dynamo/pull/17423), [PR](https://github.com/DynamoDS/Dynamo/pull/17443)
> * Added a summary chip on the canvas after each Autodesk Assistant turn, showing how many nodes it added, changed and deleted. Show zooms to those nodes and replays their highlight; Dismiss clears the highlights without changing the graph. [PR](https://github.com/DynamoDS/Dynamo/pull/17461)
> * Added a read-only preview with the trust prompt when opening a graph from an untrusted location, so large graphs no longer load before you can decline. [PR](https://github.com/DynamoDS/Dynamo/pull/17431)
> * Made the Autodesk Assistant panel available when Dynamo is launched from Alias. [PR](https://github.com/DynamoDS/Dynamo/pull/17416)

#### Enhancements
> * Updated the built-in DynamoMCP package from 0.6.6 to 0.8.4. The MCP server now listens on port 3962 by default instead of 8080 (set `DYNAMO_MCP_PORT` or `--dynamo-mcp-port` to change it), so existing MCP client configurations must be updated. It validates the Assistant's connection through the Identity SDK, rejects cross-origin web page calls, and writes an MCP activity log with credentials redacted. In Revit and Civil 3D it stops its localhost HTTP listener once the Assistant connects in-process. A new profiling tool lets the Autodesk Assistant report per-node execution times for the current graph. [PR](https://github.com/DynamoDS/Dynamo/pull/17413), [PR](https://github.com/DynamoDS/Dynamo/pull/17425), [PR](https://github.com/DynamoDS/Dynamo/pull/17428), [PR](https://github.com/DynamoDS/Dynamo/pull/17438), [PR](https://github.com/DynamoDS/Dynamo/pull/17456), [PR](https://github.com/DynamoDS/Dynamo/pull/17470)
> * Updated the built-in Autodesk Assistant package from 0.4.0 to 0.4.3. In Revit and Civil 3D, Dynamo's tools register with the host's Assistant in-process when the host supports it, and Alt, X, A opens the Assistant from the keyboard. [PR](https://github.com/DynamoDS/Dynamo/pull/17416), [PR](https://github.com/DynamoDS/Dynamo/pull/17457), [PR](https://github.com/DynamoDS/Dynamo/pull/17470)
> * Made Autodesk Assistant tools work in more hosts, including sessions without the Dynamo UI. Headless DynamoWPFCLI sessions start the MCP server only when launched with the new enable flag. [PR](https://github.com/DynamoDS/Dynamo/pull/17456)
> * Made the Autodesk Assistant panel follow the language set in Dynamo's preferences instead of the operating system language. [PR](https://github.com/DynamoDS/Dynamo/pull/17453)
> * Updated the built-in TuneUp extension to 2.0.9: table cells are read-only, rows can be copied with Ctrl+C or right-click Copy, copies and CSV exports include node IDs, and the TuneUp menu item has an access key. [PR](https://github.com/DynamoDS/Dynamo/pull/17447)
> * Added `EngineController.IsProfilingEnabled`, so extensions can check whether execution profiling is on before reading timing data or turning it off. [PR](https://github.com/DynamoDS/Dynamo/pull/17445)
> * Updated the geometry library to ASM 233.0.1. [PR](https://github.com/DynamoDS/Dynamo/pull/17441)
> * Updated the Autodesk Identity SDK (AdskIdentitySDK) to 1.21.1 to match Revit 2028. [PR](https://github.com/DynamoDS/Dynamo/pull/17411), [PR](https://github.com/DynamoDS/Dynamo/pull/17424)
> * Made Home screen templates and File > New > From Template follow the selected Dynamo language. [PR](https://github.com/DynamoDS/Dynamo/pull/17451)
> * Showed the default group style names in the current Dynamo language. [PR](https://github.com/DynamoDS/Dynamo/pull/17446)
> * Updated the FileSystem.MoveFile tooltip, search tags and help to explain that the node can also rename a file. [PR](https://github.com/DynamoDS/Dynamo/pull/17409)

#### Bug Fixes
> * Fixed profiling (TuneUp) crediting a node's execution time to other nodes after the graph had already run without profiling. [PR](https://github.com/DynamoDS/Dynamo/pull/17464)
> * Fixed the previous version's settings overwriting an existing settings file on first run, and kept a backup of a settings file that cannot be read. [PR](https://github.com/DynamoDS/Dynamo/pull/17417)
> * Fixed graph keyboard shortcuts firing while a Code Block was being edited. [PR](https://github.com/DynamoDS/Dynamo/pull/17450)
> * Corrected the Color.Multiply and Color.Divide node descriptions, which stated the opposite of the actual brightness result. [PR](https://github.com/DynamoDS/Dynamo/pull/17432)

#### Known Issues
> * Undoing a graph change made by the Autodesk Assistant (for example, asking it to "undo" after it creates a sphere or cuboid) removes the nodes but can leave their geometry displayed in the background 3D preview. Undoing from the canvas (Ctrl+Z) clears both. This will be fixed in a future release.

### 4.3.0

#### Features
> * Added a review window for Autodesk Assistant changes to Python Script nodes, showing the script before and after the change so it can be accepted or rejected, and kept the Python editor in sync with assistant edits. [PR](https://github.com/DynamoDS/Dynamo/pull/17373), [PR](https://github.com/DynamoDS/Dynamo/pull/17392)
> * Added a DynamoMCP tool that lets Autodesk Assistant move nodes to specific positions on the canvas. [PR](https://github.com/DynamoDS/Dynamo/pull/17366)
> * Added a DynamoMCP tool that lets Autodesk Assistant read the current graph as JSON. [PR](https://github.com/DynamoDS/Dynamo/pull/17366)
> * Added a DynamoMCP tool that lets Autodesk Assistant switch the Python engine, with validation of the engine name. [PR](https://github.com/DynamoDS/Dynamo/pull/17366)
> * Added a DynamoMCP tool that lets Autodesk Assistant reject its own edit to a Python Script node by restoring the previous script. [PR](https://github.com/DynamoDS/Dynamo/pull/17392)

#### Enhancements
> * Updated Dynamo to use ASM 233 for geometry operations while retaining ASM 232 compatibility. [PR](https://github.com/DynamoDS/Dynamo/pull/17343)
> * Updated the built-in DynamoMCP package from 0.6.2 to 0.6.6. [PR](https://github.com/DynamoDS/Dynamo/pull/17366), [PR](https://github.com/DynamoDS/Dynamo/pull/17392), [PR](https://github.com/DynamoDS/Dynamo/pull/17399), [PR](https://github.com/DynamoDS/Dynamo/pull/17403)
> * Improved Autodesk Assistant so it asks a short clarifying question instead of guessing when a request is ambiguous. [PR](https://github.com/DynamoDS/Dynamo/pull/17366)
> * Improved Autodesk Assistant so it edits an existing Code Block in place when its inputs change, instead of recreating it. [PR](https://github.com/DynamoDS/Dynamo/pull/17366)
> * Changed the Autodesk Assistant authorship comment in Python and Code Block scripts to show only the localized date. [PR](https://github.com/DynamoDS/Dynamo/pull/17366)
> * Improved Autodesk Assistant so graphs stay in Manual run mode while it builds them and then return to the run mode the user had. [PR](https://github.com/DynamoDS/Dynamo/pull/17403)
> * Updated the built-in Autodesk Assistant package from 0.3.8 to 0.4.0 and the ADP Desktop SDK wrapper to 7.0.14, and registered Dynamo's tools with the Autodesk Assistant in Civil 3D. [PR](https://github.com/DynamoDS/Dynamo/pull/17348), [PR](https://github.com/DynamoDS/Dynamo/pull/17390)
> * Hid the Autodesk Assistant and DynamoMCP panels when the Autodesk ADP Desktop SDK is not installed, instead of opening panels where every request failed. [PR](https://github.com/DynamoDS/Dynamo/pull/17310)
> * Updated the bundled Autodesk identity component (AdskIdentitySDK) to version 1.19.2. [PR](https://github.com/DynamoDS/Dynamo/pull/17362)
> * Changed File > Open so it opens a file directly instead of showing a submenu, and restored its label to Open... [PR](https://github.com/DynamoDS/Dynamo/pull/17346), [PR](https://github.com/DynamoDS/Dynamo/pull/17356)
> * Updated the Number, Number Slider, Integer Slider, and DateTime nodes to show an error and keep the last valid value when invalid input is typed. [PR](https://github.com/DynamoDS/Dynamo/pull/17281)
> * Stopped showing the Remove Port confirmation when removing a Python Script input port that has no custom name or description. [PR](https://github.com/DynamoDS/Dynamo/pull/17313)
> * Updated Package Manager to return to Installed Packages after publishing a new version of an existing package. [PR](https://github.com/DynamoDS/Dynamo/pull/17317), [PR](https://github.com/DynamoDS/Dynamo/pull/17381)
> * Added a workspace API that groups several changes into a single undo step, so all edits from one Autodesk Assistant prompt undo together. [PR](https://github.com/DynamoDS/Dynamo/pull/17327)
> * Added an option for callers such as DynamoMCP to add nodes to a group by its ID without selecting the group. [PR](https://github.com/DynamoDS/Dynamo/pull/17339)
> * Removed unused libraries from the Dynamo Core runtime package, including the test-only Moq.dll. [PR](https://github.com/DynamoDS/Dynamo/pull/17394), [PR](https://github.com/DynamoDS/Dynamo/pull/17396)

#### Bug Fixes
> * Fixed the Dynamo window opening off-screen when the monitor it was last used on is disconnected or rearranged. [PR](https://github.com/DynamoDS/Dynamo/pull/17321)
> * Fixed the run status showing a stale Run completed message after graph edits in Manual run mode; it now shows Ready to run. [PR](https://github.com/DynamoDS/Dynamo/pull/17398)
> * Fixed undoing a change to a Python Script node's code so the next run uses the restored code instead of the result of the undone code. [PR](https://github.com/DynamoDS/Dynamo/pull/17365)
> * Fixed Autodesk Assistant edits to a Python Script node being overwritten by a later save while the Python editor was open. [PR](https://github.com/DynamoDS/Dynamo/pull/17392)
> * Fixed Autodesk Assistant asking whether to run a graph it had already run, and reporting work as finished before it had run. [PR](https://github.com/DynamoDS/Dynamo/pull/17403)
> * Fixed Autodesk Assistant going blank in Revit after Dynamo was closed, when the Assistant had been opened while Dynamo was running. [PR](https://github.com/DynamoDS/Dynamo/pull/17359)
> * Fixed PolyCurve intersections with surfaces and across the PolyCurve seam returning incorrect results, and corrected the Solid.ThinShell input port tooltip. [PR](https://github.com/DynamoDS/Dynamo/pull/17388)
> * Fixed the Save and Save As menu items being disabled when they should have been available. [PR](https://github.com/DynamoDS/Dynamo/pull/17255)
> * Fixed Code Block nodes silently returning null when a function body calls a function that does not exist; they now show a function not found warning. [PR](https://github.com/DynamoDS/Dynamo/pull/17224)
> * Fixed the Code Block node Method not found warning disappearing after the node was edited and the graph ran again. [PR](https://github.com/DynamoDS/Dynamo/pull/17267)
> * Fixed the Custom Selection node losing its items and selection after deleting the node and undoing the delete. [PR](https://github.com/DynamoDS/Dynamo/pull/17320)
> * Fixed new Code Block nodes being added into a collapsed group when double-clicking the group. [PR](https://github.com/DynamoDS/Dynamo/pull/17282)
> * Fixed Home screen templates and File > New > From Template being empty or pointing to the wrong folder after Dynamo was moved or upgraded with a stale template path in settings. [PR](https://github.com/DynamoDS/Dynamo/pull/17309)
> * Fixed Dynamo failing to save a graph, or no longer protecting the templates folder, when the configured template location was unavailable. [PR](https://github.com/DynamoDS/Dynamo/pull/17254)
> * Fixed misleading console messages when a save into the protected templates folder was blocked. [PR](https://github.com/DynamoDS/Dynamo/pull/17315), [PR](https://github.com/DynamoDS/Dynamo/pull/17318)
> * Fixed the node autocomplete marker being clipped on ports at some display scale factors. [PR](https://github.com/DynamoDS/Dynamo/pull/17336)

#### Security Fixes
> * Shipped Autodesk-signed copies of the libiconv.dll and libintl.dll libraries used by the geometry library. [PR](https://github.com/DynamoDS/Dynamo/pull/17402)
> * Updated third-party components, including HtmlSanitizer, System.Drawing.Common, Magick.NET, Newtonsoft.Json, and RestSharp, to versions with no known security advisories. [PR](https://github.com/DynamoDS/Dynamo/pull/17383)
> * Updated the splash screen, Home screen, Package Publish Wizard, Notification Center, and Library components to releases with updated third-party libraries. [PR](https://github.com/DynamoDS/Dynamo/pull/17382)

### 4.2.3

#### Enhancements
> * Updated the built-in DynamoMCP package from 0.6.2 to 0.6.7. [PR](https://github.com/DynamoDS/Dynamo/pull/17429)

#### Bug Fixes
> * Fixed Autodesk Assistant access token validation on hosts with ADP Desktop SDK 7.0.4 and later by validating tokens through the Identity SDK directly, so the device session check is enforced. [PR](https://github.com/DynamoDS/Dynamo/pull/17429)

### 4.2.2

#### Enhancements
> * Updated the built-in DynamoMCP package from 0.5.6 to 0.6.2. [PR](https://github.com/DynamoDS/Dynamo/pull/17352)
> * Added API methods to collapse and expand node groups programmatically, with the canvas updating to match. [PR](https://github.com/DynamoDS/Dynamo/pull/17351)
> * Improved how quickly Autodesk Assistant builds graphs by running the graph once per batch of edits instead of once per edit. [PR](https://github.com/DynamoDS/Dynamo/pull/17352)
> * Enabled the DynamoMCP server to start in headless Dynamo sessions, such as DynamoCLI. [PR](https://github.com/DynamoDS/Dynamo/pull/17352)
> * Enabled Autodesk Assistant to work with Dynamo in Civil 3D by validating access tokens when the host application cannot validate them itself. [PR](https://github.com/DynamoDS/Dynamo/pull/17352)
> * Made access token validation more reliable by loading the identity library from a fixed location, retrying temporary errors, and checking at startup that validation works. [PR](https://github.com/DynamoDS/Dynamo/pull/17352)
> * Added a comment identifying Autodesk Assistant as the author at the start of Python and Code Block scripts it writes. [PR](https://github.com/DynamoDS/Dynamo/pull/17352)
> * Improved Autodesk Assistant so it changes existing nodes in place instead of rebuilding them. [PR](https://github.com/DynamoDS/Dynamo/pull/17352)

#### Features
> * Added DynamoMCP tools that let Autodesk Assistant export canvas screenshots and node help documents, cancel a graph run, find nodes, add nodes to groups, collapse groups, switch the run mode, read node values, and read recent Dynamo log lines. [PR](https://github.com/DynamoDS/Dynamo/pull/17352)

#### Bug Fixes
> * Fixed cancelling a graph run so it stops the evaluation in progress instead of starting a new run. [PR](https://github.com/DynamoDS/Dynamo/pull/17350)
> * Fixed graphs saved by Autodesk Assistant losing node positions, groups, notes, and renamed nodes. [PR](https://github.com/DynamoDS/Dynamo/pull/17352)
> * Fixed Autodesk Assistant connecting Code Block inputs to the wrong port. [PR](https://github.com/DynamoDS/Dynamo/pull/17352)
> * Fixed Code Block inputs created by Autodesk Assistant not matching the type of the connected node. [PR](https://github.com/DynamoDS/Dynamo/pull/17352)
> * Fixed Autodesk Assistant being unable to select an item in dropdown nodes. [PR](https://github.com/DynamoDS/Dynamo/pull/17352)
> * Fixed graphs saved through an Autodesk Assistant prompt not appearing in Recent Files. [PR](https://github.com/DynamoDS/Dynamo/pull/17352)
> * Fixed transform gizmos being left in the 3D background preview after Autodesk Assistant edits. [PR](https://github.com/DynamoDS/Dynamo/pull/17352)
> * Fixed errors when an undo group was closed from a background thread. [PR](https://github.com/DynamoDS/Dynamo/pull/17352)

#### Security Fixes
> * Removed a developer-only access token validation bypass from shipped DynamoMCP builds. [PR](https://github.com/DynamoDS/Dynamo/pull/17352)

### 4.2.1

#### Enhancements
> * Enabled host applications that run their own Autodesk Assistant to register the DynamoMCP server on their own schedule, instead of only while Dynamo itself is open. [PR](https://github.com/DynamoDS/Dynamo/pull/17301)

#### Bug Fixes
> * Fixed the Autodesk Assistant panel not resizing when the extensions sidebar was resized, maximized, or dragged with the splitter. [PR](https://github.com/DynamoDS/Dynamo/pull/17301)

#### Security Fixes
> * Updated the Autodesk Assistant package to 0.3.8 to deliver a signed satellite resource assembly [PR](https://github.com/DynamoDS/Dynamo/pull/17301):
- `en-US\AutodeskAssistantViewExtension.resources.dll`

### 4.2.0

#### Features
> * Added Autodesk Assistant as a new built-in package in Dynamo. [PR](https://github.com/DynamoDS/Dynamo/pull/17187)
> * Added DynamoMCP as a new built-in package in Dynamo. [PR](https://github.com/DynamoDS/Dynamo/pull/17165)
> * Enabled templates to open as a new editable workspace from File > New > From Template, replacing the previous File > Open > Template workflow. [PR](https://github.com/DynamoDS/Dynamo/pull/17098), [PR](https://github.com/DynamoDS/Dynamo/pull/17107)
> * Added Curve_Validate as a shipped custom node definition, available under Add-ons and for use with the Make a Custom Node template. [PR](https://github.com/DynamoDS/Dynamo/pull/17201)
> * Added a public interface exposing type information for Define Data nodes, so automation tools can read a graph's expected data shape without opening it in Dynamo. [PR](https://github.com/DynamoDS/Dynamo/pull/17040)

#### Enhancements
> * Extended no-network mode enforcement to WebView2-based surfaces such as the splash screen, closing a gap where those surfaces could bypass no-network restrictions. [PR](https://github.com/DynamoDS/Dynamo/pull/17232)
> * Disabled the Publish Online button in Package Manager for users who are not the package owner or maintainer. [PR](https://github.com/DynamoDS/Dynamo/pull/17200)
> * Enabled group style lists to scroll instead of being cut off when there are many styles. [PR](https://github.com/DynamoDS/Dynamo/pull/17205)
> * Updated context menu items with submenus to show a white chevron when hovered or expanded, matching the menu label. [PR](https://github.com/DynamoDS/Dynamo/pull/17124)
> * Improved template save validation so Dynamo no longer allows saving graphs inside the shipped Templates folder tree. [PR](https://github.com/DynamoDS/Dynamo/pull/17190)
> * Updated the Home screen so Recent Files and Templates refresh automatically, and improved the warning shown when a Home file has been deleted or moved. [PR](https://github.com/DynamoDS/Dynamo/pull/17161), [PR](https://github.com/DynamoDS/Dynamo/pull/17169)
> * Extended the Home and End keyboard shortcuts so notes are included when navigating to the leftmost or rightmost item on the canvas. [PR](https://github.com/DynamoDS/Dynamo/pull/17148)
> * Added tooltips explaining why Package Manager and custom-node Publish menu entries are disabled while Dynamo is running in no-network mode. [PR](https://github.com/DynamoDS/Dynamo/pull/17149), [PR](https://github.com/DynamoDS/Dynamo/pull/17217)
> * Added keyboard shortcuts to toggle the Library and Extensions sidebars. [PR](https://github.com/DynamoDS/Dynamo/pull/17033)
> * Updated the shipped en-US template graphs (Create a Graph, Import and Export Workflow, Make a Custom Node, and Curve_Validate) for 4.2.0, improving group organization and removing unused sample data files. [PR](https://github.com/DynamoDS/Dynamo/pull/17250)
> * Renamed the DynamoMCP tool getInstallationInfo to get_installation_info for consistency with standard naming conventions. This is a breaking change for any automation calling the tool by its old name (DYN-10703).

#### Bug Fixes
> * Fixed a random crash that could occur when node info or warning messages updated while a graph was re-evaluating. [PR](https://github.com/DynamoDS/Dynamo/pull/17262)
> * Fixed the Dynamo Player sample file incorrectly appearing under Revit sample files. [PR](https://github.com/DynamoDS/Dynamo/pull/17280)
> * Fixed a legacy warning message that could disappear too early when opening graphs containing pre-3.0 SOAP-formatted trace data. [PR](https://github.com/DynamoDS/Dynamo/pull/17219)
> * Fixed missing input and output data types in the Documentation Browser for variadic nodes such as String.Concat, String.Join, and Curve Mapper. [PR](https://github.com/DynamoDS/Dynamo/pull/17208), [PR](https://github.com/DynamoDS/Dynamo/pull/17141)
> * Fixed an issue where migrating a Python node to a newer engine left custom node definitions marked as unsaved, preventing the containing package from being published in the same session. [PR](https://github.com/DynamoDS/Dynamo/pull/17185)
> * Fixed incorrect package compatibility warnings shown during installation when a package was already marked compatible by the compatibility matrix. [PR](https://github.com/DynamoDS/Dynamo/pull/17173)
> * Fixed variadic nodes (such as String.Concat, String.Join, and List.Join) so each input port's Use Levels setting applies independently, instead of one port's setting affecting the others. [PR](https://github.com/DynamoDS/Dynamo/pull/17176), [PR](https://github.com/DynamoDS/Dynamo/pull/17147)
> * Fixed the port context menu closing immediately after opening with a left-click. [PR](https://github.com/DynamoDS/Dynamo/pull/17183)
> * Fixed a crash exporting a very large workspace as an image; the export now fails gracefully with a message instead. [PR](https://github.com/DynamoDS/Dynamo/pull/17194)
> * Fixed nodes executing twice after reconnecting a wire. [PR](https://github.com/DynamoDS/Dynamo/pull/17095)
> * Fixed the orbit wheel indicator persisting in the 3D preview after releasing ESC in the middle of an orbit. [PR](https://github.com/DynamoDS/Dynamo/pull/17096)
> * Fixed an issue where declining a package install that conflicted with an already-installed package could still copy the new package's files into the packages folder. [PR](https://github.com/DynamoDS/Dynamo/pull/17099)
> * Fixed opening legacy XML-format template files. [PR](https://github.com/DynamoDS/Dynamo/pull/17102)
> * Fixed the Watch node showing empty or truncated labels for dictionary keys that contain colons. [PR](https://github.com/DynamoDS/Dynamo/pull/17080)
> * Fixed extrusion of open PolyCurves producing incorrect mesh geometry. [PR](https://github.com/DynamoDS/Dynamo/pull/17079)
> * Fixed leftover frozen geometry not being cleaned up when its parent node is deleted. [PR](https://github.com/DynamoDS/Dynamo/pull/17069)
> * Fixed a breadcrumb display collision in the Documentation Browser for the String node. [PR](https://github.com/DynamoDS/Dynamo/pull/17067)
> * Fixed a crash exporting Graph Node Manager data to CSV on empty or new workspaces. [PR](https://github.com/DynamoDS/Dynamo/pull/17054)
> * Fixed non-uniform scaling not being applied correctly to certain geometry transforms. [PR](https://github.com/DynamoDS/Dynamo/pull/17042)
> * Fixed Curve.Project adding extra unnecessary knots when projecting onto a plane. [PR](https://github.com/DynamoDS/Dynamo/pull/17051)
> * Fixed unpinning a note inside a group causing the note to be ejected from the group. [PR](https://github.com/DynamoDS/Dynamo/pull/17043)
> * Fixed a splash screen crash caused by closing the splash window while a WebView2 callback was still in progress. [PR](https://github.com/DynamoDS/Dynamo/pull/17038)
> * Fixed Define Data so a Player-provided value is honored even when the node's own input connection is empty. [PR](https://github.com/DynamoDS/Dynamo/pull/17154)
> * Fixed Define Data rejecting valid JSON list values (such as [0.0, 1.0, 2.0]) provided through Player for list-typed inputs. [PR](https://github.com/DynamoDS/Dynamo/pull/17242)

### 4.1.3

#### Bug Fixes

> * Fixed a geometry intersection regression that produced incorrect geometry in Civil 3D, by updating to LibG 4.0.0.6445/6446. [PR](https://github.com/DynamoDS/Dynamo/pull/17376)
> * Fixed the process `PATH` growing every time Dynamo looked up the Autodesk Shared Components install location. [PR](https://github.com/DynamoDS/Dynamo/pull/17377)

### 4.1.2

#### Bug Fixes

> * Fixed pop-up menus and toast notifications (including the element-binding message and the "Modify list @ level" menu) that would appear for a split second and then disappear. [PR](https://github.com/DynamoDS/Dynamo/pull/17179)

#### Security Fixes
> * Updated LibG version [PR](https://github.com/DynamoDS/Dynamo/pull/17178) to deliver signed LibG binaries: 
- `en-GB\ProtoGeometry.resources.dll`
- `en-GB\LibG.ProtoInterface.resources.dll`

#### Enhancements
> * Added Locale property to ExtensionStartupParams to pass the active UI locale to extension applications such as LibG at startup. [PR](https://github.com/DynamoDS/Dynamo/pull/17182) This change is required to support the new LibG version.

### 4.1.1

#### Bug Fixes

> * Fix incorrect UV scaling normalization for surfaces with degenerate boundary isolines (sphere poles, cone apex), restoring correct Delaunay/Voronoi tessellation on those surfaces. [PR](https://github.com/DynamoDS/Dynamo/pull/17077)
> * Fix Satellite assemblies leaking into pt-BR build output. [PR](https://github.com/DynamoDS/Dynamo/pull/17082)
> * Fix PathManager version resolution for host integrations and Sandbox. [PR](https://github.com/DynamoDS/Dynamo/pull/17083)
> * Fix issue with the engine returns interface type instead of concrete type for IDisposable objects. [PR](https://github.com/DynamoDS/Dynamo/pull/17092)
> * Fix Crash (SynchronizationLockException in WPF's CommandManager) that occurred in Dynamo for Civil 3D after performing a Save As to a new file while running in Automatic evaluation mode. [PR](https://github.com/DynamoDS/Dynamo/pull/17071)
> * Fix Crash when launching "Getting Started" guide [PR](https://github.com/DynamoDS/Dynamo/pull/17111)


### 4.1.0

#### Features

> * Users can now edit, remove, and reset default node group styles from Preferences. [PR](https://github.com/DynamoDS/Dynamo/pull/16969)
> * Added Home and End keyboard shortcuts to navigate to the leftmost and rightmost nodes on the canvas. [PR](https://github.com/DynamoDS/Dynamo/pull/16873)
> * Activating an extension while the Extensions panel is minimized now auto-expands it to the default width. [PR](https://github.com/DynamoDS/Dynamo/pull/16897)
> * Clicking the Sidebar button when the Extensions panel is minimized now expands it to the default width. [PR](https://github.com/DynamoDS/Dynamo/pull/16858)
> * Added an Autodesk badge next to DynamoTeam-maintained packages in Package Manager. [PR](https://github.com/DynamoDS/Dynamo/pull/16830)
> * Deleting an inline Watch node now preserves upstream and downstream port connections by rewiring connectors. [PR](https://github.com/DynamoDS/Dynamo/pull/16884)
> * Added a new "AutoSync" setting for the Documentation Browser to automatically follow the currently selected node. [PR](https://github.com/DynamoDS/Dynamo/pull/16887)
> * Added an online status indicator (globe icon with LED light) in the bottom status bar. [PR](https://github.com/DynamoDS/Dynamo/pull/16629)
> * Extensions menu now appears alongside other menus at the top of the home screen. [PR](https://github.com/DynamoDS/Dynamo/pull/16771)
> * Added a flag to enable or disable notifications for unsafe paths. [PR](https://github.com/DynamoDS/Dynamo/pull/16882)
> * All view extensions from the right side panel are now closed when the Interactive Tour starts. [PR](https://github.com/DynamoDS/Dynamo/pull/16883)
> * Added a splash-screen message prompting users to restart Dynamo after importing settings, with an option to reset. [PR](https://github.com/DynamoDS/Dynamo/pull/16878)
> * Added support for detecting and logging the loaded ASM (ShapeManager) version and path to the console. [PR](https://github.com/DynamoDS/Dynamo/pull/16892)
> * Added a comprehensive Dynamo graph file specification as JSON Schema and Markdown documentation. [PR](https://github.com/DynamoDS/Dynamo/pull/16919)
> * Type-forwarded `NodeCategoryAttribute` to DynamoServices so external node libraries can control Create/Actions/Query grouping without referencing DynamoCore. [PR](https://github.com/DynamoDS/Dynamo/pull/16914)
> * Made `ActionGroupDisposable` nestable to support easily groupable undo-redo actions. [PR](https://github.com/DynamoDS/Dynamo/pull/16923)
> * Added icons for NurbsCurve.PeriodicKnots and NurbsCurve.PeriodicControlPoints nodes. [PR](https://github.com/DynamoDS/Dynamo/pull/16931)
> * Added documentation and UI assets for the Geometry.ProjectMany node. [PR](https://github.com/DynamoDS/Dynamo/pull/16865)
> * Added node documentation for NurbsCurve.PeriodicKnots and NurbsCurve.PeriodicControlPoints. [PR](https://github.com/DynamoDS/Dynamo/pull/16905)
> * Embedded 32×32 and 128×128 PNG icons into Units, Symbols, Quantity, and Utilities assemblies. [PR](https://github.com/DynamoDS/Dynamo/pull/16829)
> * Standardized WebView2 security settings and disabled browser accelerator keys across all WebView2 instances. [PR](https://github.com/DynamoDS/Dynamo/pull/16854)

#### Templates

> * Template files on the start page now display thumbnail preview images. [PR](https://github.com/DynamoDS/Dynamo/pull/16981)
> * Renamed template display names from internal identifiers to human-readable titles ahead of localization. [PR](https://github.com/DynamoDS/Dynamo/pull/16934)
> * Updated the File → Open → Template dialog to only allow template files, disallowing DYF files. [PR](https://github.com/DynamoDS/Dynamo/pull/16954)
> * Updated DynamoHome to v1.0.27, introducing placeholder icons for graphs and templates without custom thumbnails. [PR](https://github.com/DynamoDS/Dynamo/pull/16984)
> * Updated ContinuousLocalization.yml with file rules for newly added templates. [PR](https://github.com/DynamoDS/Dynamo/pull/16929)

#### Bug Fixes

> * Fixed wrong AppData version directory (`10.0` instead of `4.1`) caused by `TraverseForExecutableAssembly` picking up .NET runtime assemblies in Sandbox. [PR](https://github.com/DynamoDS/Dynamo/pull/17018)
> * Fixed crash when closing the node autocomplete window with Alt+F4. [PR](https://github.com/DynamoDS/Dynamo/pull/17016)
> * Fixed crash when simultaneously moving and deleting a node with the Node AutoComplete bar open. [PR](https://github.com/DynamoDS/Dynamo/pull/16958)
> * Fixed a bug where deleting a node with a pinned note left the note orphaned in the workspace. [PR](https://github.com/DynamoDS/Dynamo/pull/16982)
> * Fixed a bug where pins shifted upward after saving and reloading a graph. [PR](https://github.com/DynamoDS/Dynamo/pull/16950)
> * Fixed a bug where connector pins were lost when using Save As on a graph. [PR](https://github.com/DynamoDS/Dynamo/pull/16945)
> * Fixed a bug where copying and pasting a selection with pins did not include the pins. [PR](https://github.com/DynamoDS/Dynamo/pull/16944)
> * Improved connector reconnection so pins are preserved through drag operations using transient pins, with added safety hardening. [PR](https://github.com/DynamoDS/Dynamo/pull/16909)
> * Fixed a bug where pinning or unpinning a note could not be undone with Ctrl+Z and repeated undo produced unpredictable behavior. [PR](https://github.com/DynamoDS/Dynamo/pull/16942)
> * Fixed selection state not clearing when unpinning a note from a node; also fixed undo of pin/unpin for notes loaded from file. [PR](https://github.com/DynamoDS/Dynamo/pull/16953)
> * Unified undo behavior to correctly restore both nodes and their pinned notes. [PR](https://github.com/DynamoDS/Dynamo/pull/16920)
> * Fixed connector-change leaks and redundant disposals on workspace close. [PR](https://github.com/DynamoDS/Dynamo/pull/16946)
> * Fixed a bug where Info and Warning bubbles could not coexist on non-chart nodes. [PR](https://github.com/DynamoDS/Dynamo/pull/16955)
> * Fixed info bubbles not rendering above nodes and notes when visible. [PR](https://github.com/DynamoDS/Dynamo/pull/16893)
> * Fixed node info messages to show or hide according to the Dynamo version in which the graph was created. [PR](https://github.com/DynamoDS/Dynamo/pull/16924)
> * Fixed custom graph property value text field not wrapping properly. [PR](https://github.com/DynamoDS/Dynamo/pull/16941)
> * Fixed text wrapping for custom property values in the Graph Properties panel so action buttons remain visible at narrow widths. [PR](https://github.com/DynamoDS/Dynamo/pull/16847)
> * Fixed Graph Properties panel refresh and ExtensionData persistence. [PR](https://github.com/DynamoDS/Dynamo/pull/16855)
> * Fixed two pan/zoom crashes: shared BitmapCache on the WPF rendering thread and a related rapid-editing issue on large graphs. [PR](https://github.com/DynamoDS/Dynamo/pull/16891)
> * Fixed gizmo redraw failure during drag and camera drift when zoomed in close. [PR](https://github.com/DynamoDS/Dynamo/pull/16852)
> * Fixed the port context menu remaining open when the Dynamo window loses focus. [PR](https://github.com/DynamoDS/Dynamo/pull/16763)
> * Fixed missing group styles lookup to use `FirstOrDefault` and only apply an updated style if a match was found. [PR](https://github.com/DynamoDS/Dynamo/pull/16985)
> * Fixed the open-containing-folder action on sample files always opening the `en-US` directory regardless of the user's locale. [PR](https://github.com/DynamoDS/Dynamo/pull/16871)
> * Fixed premature garbage collection of geometry objects stored inside CLR containers when a downstream node's output type changes. [PR](https://github.com/DynamoDS/Dynamo/pull/16821)
> * Fixed the C3D AppData extra version folder issue by validating assembly versions and creating only the host version folder. [PR](https://github.com/DynamoDS/Dynamo/pull/16951)
> * Fixed handling of invalid input values pushed by the AI Assistant (e.g., Revit categories). [PR](https://github.com/DynamoDS/Dynamo/pull/16728)
> * Fixed `PhoneticRun` elements displaying in the OpenXMLImportExcel node. [PR](https://github.com/DynamoDS/Dynamo/pull/16607)
> * Updated the splash screen restart message after settings import to reflect the actual required workflow. [PR](https://github.com/DynamoDS/Dynamo/pull/16916)

#### Geometry & LibG Updates

> * Updated LibG NuGet for geometry transform bug fixes. [PR](https://github.com/DynamoDS/Dynamo/pull/17019)
> * Improved Voronoi and Delaunay surface tessellation with a relative edge-length filter and UV clamping for out-of-range input. [PR](https://github.com/DynamoDS/Dynamo/pull/16957)
> * Fixed Voronoi diagram and Delaunay triangulation and updated the MIConvexHull package. [PR](https://github.com/DynamoDS/Dynamo/pull/16862)
> * Unified `PolyCurve.ByPoints` and `Polygon.ByPoints` behavior; `Curve.PullOntoPlane`/`PullOntoSurface` now return concrete curve types with performance improvements. [PR](https://github.com/DynamoDS/Dynamo/pull/16908)
> * Added periodic NURBS curve APIs (`PeriodicControlPoints`, `PeriodicKnots`) and scale-adaptive tolerance for surface stitching. [PR](https://github.com/DynamoDS/Dynamo/pull/16896)
> * Updated LibG NuGet packages to 4.0.0.4313. [PR](https://github.com/DynamoDS/Dynamo/pull/16949)
> * `PolyCurve.ByGroupedCurves` and `Arc.ByStartEndAndTangencies` are now grouped under creation nodes in the library. [PR](https://github.com/DynamoDS/Dynamo/pull/16926)
> * Updated LibG NuGet packages to 4.0.0.3915. [PR](https://github.com/DynamoDS/Dynamo/pull/16856)
> * Updated DynamoCore.csproj for the correct version of the `LibG_ASM231` NuGet package. [PR](https://github.com/DynamoDS/Dynamo/pull/16868)

#### Performance Improvements

> * Improved UI responsiveness by deferring expensive operations to the Dispatcher and adding null-safety and caching in view models. [PR](https://github.com/DynamoDS/Dynamo/pull/16947)
> * Fixed severe performance degradation when marshaling large numbers of geometry objects by using identity-based hash codes to eliminate hash collisions. [PR](https://github.com/DynamoDS/Dynamo/pull/16754)

#### Package Manager

> * Installed packages in the Search tab now display which version is currently installed. [PR](https://github.com/DynamoDS/Dynamo/pull/16853)
> * Added a button to copy compatibility info from a previous package version. [PR](https://github.com/DynamoDS/Dynamo/pull/16831)
> * Updated PackageManagerWizard version to reflect latest changes. [PR](https://github.com/DynamoDS/Dynamo/pull/16869)
> * Fixed Home and End keys to work correctly within the Package Manager publish form. [PR](https://github.com/DynamoDS/Dynamo/pull/16886)

#### PythonNet3

> * Updated Python samples to use PythonNet3. [PR](https://github.com/DynamoDS/Dynamo/pull/16600)
> * Removed purple syntax highlighting from Python nodes. [PR](https://github.com/DynamoDS/Dynamo/pull/16615)

#### Build & Infrastructure

> * Bumped master branch version to 4.2.0 following the creation of the RC4.1.0 release candidate. [PR](https://github.com/DynamoDS/Dynamo/pull/16996)
> * Upgraded performance tests to .NET 10. [PR](https://github.com/DynamoDS/Dynamo/pull/16848)
> * Improved npm registry reachability check by replacing `Invoke-WebRequest` with a `WebClient`-based function. [PR](https://github.com/DynamoDS/Dynamo/pull/16834)
> * Allowed .NET 10 SDK patch version roll-forward by changing the `rollForward` policy in `global.json` from `disable` to `patch`. [PR](https://github.com/DynamoDS/Dynamo/pull/16815)
> * Marked the `ResetCypythonLogsToConsoleAfterRun` test as a known failure to prevent CI blocking. [PR](https://github.com/DynamoDS/Dynamo/pull/16822)
> * Excluded a failing test on master to unblock builds while investigating. [PR](https://github.com/DynamoDS/Dynamo/pull/16797)
> * Fixed a stale submenu state in the group style customization test by opening the menu through the real right-click event path. [PR](https://github.com/DynamoDS/Dynamo/pull/16983)
> * Updated the `setnpmreg` script. [PR](https://github.com/DynamoDS/Dynamo/pull/16713) [PR](https://github.com/DynamoDS/Dynamo/pull/16706) [PR](https://github.com/DynamoDS/Dynamo/pull/16523)
> * Updated the .NET SDK version. [PR](https://github.com/DynamoDS/Dynamo/pull/16662)

#### AI Agent Skills & Tooling

> * Canonicalized agent skills under `.agents/skills` and added wrapper regeneration for cross-IDE syncing (VSCode, Cursor, Claude Code). [PR](https://github.com/DynamoDS/Dynamo/pull/16977)
> * Improved cross-tool agent skill consistency with canonical `.agents/` directory, Copilot wrapper sync, and CI drift checks. [PR](https://github.com/DynamoDS/Dynamo/pull/16962)
> * Refactored the `dynamo-dotnet-expert` agent skill into a lean navigation hub with extracted asset files. [PR](https://github.com/DynamoDS/Dynamo/pull/16970)
> * Added the `dynamo-unit-testing` agent skill. [PR](https://github.com/DynamoDS/Dynamo/pull/16960)
> * Added the `validate-skills` CI workflow. [PR](https://github.com/DynamoDS/Dynamo/pull/16961)
> * Added three experimental architecture agents: Codebase Patterns, Ecosystem Reviewer, and a modular skill writer. [PR](https://github.com/DynamoDS/Dynamo/pull/16943)
> * Added AI agent skills, rules, and IDE configuration for Dynamo development. [PR](https://github.com/DynamoDS/Dynamo/pull/16952)
> * Improved the Content Designer agent with hallucination guardrails and PR-based node descriptions. [PR](https://github.com/DynamoDS/Dynamo/pull/16912)
> * Added a UX Designer agent skill aligned to the Autodesk Weave Design System. [PR](https://github.com/DynamoDS/Dynamo/pull/16911)
> * Injected the Content Designer agent skill into the main repo. [PR](https://github.com/DynamoDS/Dynamo/pull/16898)
> * Flattened agent skills directory structure for GitHub compatibility. [PR](https://github.com/DynamoDS/Dynamo/pull/16899)
> * Added a C# Janitor agent for automated code cleanup. [PR](https://github.com/DynamoDS/Dynamo/pull/16877)
> * Expanded `.github/copilot-instructions.md` with comprehensive repository context and build commands. [PR](https://github.com/DynamoDS/Dynamo/pull/16828)
> * Moved markdown comment to the bottom of PR templates. [PR](https://github.com/DynamoDS/Dynamo/pull/16966)

#### QoL & Dependency Updates

> * Bumped `@dynamods/dynamo-home` npm package from 1.0.27 to 1.0.28. [PR](https://github.com/DynamoDS/Dynamo/pull/17004)
> * Updated `DynamoVisualProgramming.Analytics` to 4.2.4.11548 for .NET 10 compatibility. [PR](https://github.com/DynamoDS/Dynamo/pull/16940)
> * Updated `DynamoVisualProgramming.Analytics` from 4.2.3.10496 to 4.2.4.11175. [PR](https://github.com/DynamoDS/Dynamo/pull/16845)


### 3.3.2
> * Backported .NET 10 framework support from RC4.0.x branches. Migrates from .NET 8.0 → .NET 10.0.100 (LTS, final release).

### 3.7.0
> * Backported .NET 10 framework support from RC4.0.x branches. Migrates from .NET 8.0 → .NET 10.0.100 (LTS, final release). Framework changes only—PythonNet3 features excluded.


### 3.6.2
#### Bug Fixes
> * Fixed two distinct crashes reported together because both manifest during rapid pan/zoom + editing workflows on large graphs.. [PR](https://github.com/DynamoDS/Dynamo/pull/16891)


### 4.0.2
> * Revised Sample File Directory Traversal [PR](https://github.com/DynamoDS/Dynamo/pull/16823)

> * Added an Untrusted Paths Notifications in console and in notifications when a 'ProgramData' path is detected in preferences [PR](https://github.com/DynamoDS/Dynamo/pull/16833)

> * Updated WebView2 Cache Folder location [PR](https://github.com/DynamoDS/Dynamo/pull/16835)

> * Updated PythonNet3 engine package to version 1.4.8, fixed an issue with the engine returns interface type instead of concrete type for IDisposable objects [PR](https://github.com/DynamoDS/Dynamo/pull/16843)


### 4.0.1

> * Fixed an issue with Geometry.DistanceTo with points.

> * This fixes a bug, where Dynamo could skip PythonNet3 auto-migration in an edge case: two consecutively opened graphs can share the same workspace GUID, causing CPython nodes in the second graph to be left on CPython3.

> * Prevents creation of new backups when the current graph is itself a CPython backup file. Disables the tooltip for the 2→3 migration assistant when the button is not available.

> * Corrected the spelling of 'Downstream' in the Connector Context Menu

> * Adding scrollbar in the GraphProperties (this change will make to disappear the scrollbar in the CustomProperties section).

> * Remove revit samples from other locales

> * SplashScreen crashing when having opened DynamoPlayer

> * Bug fix where the CPython > PythonNet3 auto-migration failed for custom nodes containing multiple nested levels.

> * Removed mention of IronPython from the help doc content.

> * Bug fix where the CPython > PythonNet3 auto-migration failed for custom nodes containing multiple nested levels.

### 4.0.0

#### Features

> * Added a workflow to automatically sync documentation HTML changes to the src folder. [PR](https://github.com/DynamoDS/Dynamo/pull/16504)
> * Created a test pull request for the new HTML auto-replace workflow. [PR](https://github.com/DynamoDS/Dynamo/pull/16509)
> * Replaced CodeDom-based string escaping with DesignScript-specific logic and added corresponding tests. [PR](https://github.com/DynamoDS/Dynamo/pull/16501)
> * Added global.json to pin the .NET SDK version and updated build scripts and workflows. [PR](https://github.com/DynamoDS/Dynamo/pull/16517)
> * Added support for view extensions to inject menu items into the File menu and updated the Graph Metadata extension. [PR](https://github.com/DynamoDS/Dynamo/pull/16476)
> * Updated the default Samples folder path for DynamoSandbox and ensured sample files are copied during build. [PR](https://github.com/DynamoDS/Dynamo/pull/16578)
> * Improved handling of large package uploads by adding asynchronous processing and UI progress feedback. [PR](https://github.com/DynamoDS/Dynamo/pull/16375)
> * Added analytics support for external components using a category-based TrackEvent overload. [PR](https://github.com/DynamoDS/Dynamo/pull/16597)
> * Modified the Wix installer project to include the samples folder in the release. [PR](https://github.com/DynamoDS/Dynamo/pull/16611)
> * Automatically reverted to ObjectType matching when the machine learning autocomplete agreement was unchecked. [PR](https://github.com/DynamoDS/Dynamo/pull/16616)
> * Added analytics tracking for user interactions with the autocomplete agreement checkbox. [PR](https://github.com/DynamoDS/Dynamo/pull/16623)
> * Added analytics to track machine learning Terms of Use acceptance on shutdown (auto-cherry-picked for version 4.0). [PR](https://github.com/DynamoDS/Dynamo/pull/16628)
> * Added a checkmark to the File > Show Graph Properties > General menu item and enabled panel toggling on click. [PR](https://github.com/DynamoDS/Dynamo/pull/16608)
> * Updated PackageManagerWizard to version 0.0.24. [PR](https://github.com/DynamoDS/Dynamo/pull/16622)
> * This includes the updated wizard that can handle a large number of file uploads into a package.
> * Shows a progress bar to track upload progress
> * PolyCurve direction is now consistently determined by the direction of the first curve from the input curves array that belongs to it. This may lead to breaking behavior in old graphs in favor of consistency and predictability. “DefaultEnableLegacyPolyCurveBehavior” can be set to “true” in your DynamoPreferences.xml, the previous default, if old behavior is desired. 

#### Bug Fixes

> * Prevented Dynamo from loading packages from ProgramData when outdated settings were present. [PR](https://github.com/DynamoDS/Dynamo/pull/16492)
> * Fixed the secret token used by the Autoreplace HTML GitHub Action to ensure correct permissions. [PR](https://github.com/DynamoDS/Dynamo/pull/16511)
> * Fixed the HTML documentation update workflow to correctly set the remote URL with a token for branch pushes. [PR](https://github.com/DynamoDS/Dynamo/pull/16533)
> * Fixed an issue where the connection was aborted when panning with the middle mouse wheel. [PR](https://github.com/DynamoDS/Dynamo/pull/16519)
> * Fixed the ColorRange node color rendering issue. [PR](https://github.com/DynamoDS/Dynamo/pull/16532)
> * Fixed a bug in local package initialization when no internet connection is available. [PR](https://github.com/DynamoDS/Dynamo/pull/16564)
> * Fixed Forge unit type tests to support cross-version schema compatibility. [PR](https://github.com/DynamoDS/Dynamo/pull/16571)
> * Fixed duplication of custom group styles in the Revit host environment. [PR](https://github.com/DynamoDS/Dynamo/pull/16558)
> * Prevented the notification toast from appearing on double-click. [PR](https://github.com/DynamoDS/Dynamo/pull/16580)
> * Fixed inconsistent behavior with replication guides and default arguments. [PR](https://github.com/DynamoDS/Dynamo/pull/16594)
> * Corrected file information handling during package publishing for custom node workspaces. [PR](https://github.com/DynamoDS/Dynamo/pull/16603)
> * Fixed a race condition in the package publishing UI to ensure success messages are displayed correctly. [PR](https://github.com/DynamoDS/Dynamo/pull/16601)
> * Ensured the Python migration toast notification closes when the graph is closed. [PR](https://github.com/DynamoDS/Dynamo/pull/16599)
> * Fixed package installation to use the correct DynamoRevit version path for storing packages. [PR](https://github.com/DynamoDS/Dynamo/pull/16528)
> * Fixed a memory leak and prevented process hanging in an alternate pull request. [PR](https://github.com/DynamoDS/Dynamo/pull/16606)
> * Fixed the build for PythonMigrationViewExtension by exposing an internal method. [PR](https://github.com/DynamoDS/Dynamo/pull/16610)
> * Handled PhoneticRun elements in Excel nodes to prevent them from displaying in the OpenXMLImportExcel node. [PR](https://github.com/DynamoDS/Dynamo/pull/16607)
> * Fixed blank quantity dropdowns in unit conversion nodes when opening version 1 schema graphs on ASC 2026+. [PR](https://github.com/DynamoDS/Dynamo/pull/16621)
> * Fixed a crash related to DynamoSettings.xml path logic on first run by distinguishing Sandbox vs host environments. [PR](https://github.com/DynamoDS/Dynamo/pull/16614)
> * Fixed a crash when C:\ProgramData\Dynamo was missing by checking directory existence. [PR](https://github.com/DynamoDS/Dynamo/pull/16633)
> * Fixed frontend notification behavior when cancelling folder selection during package publishing. [PR](https://github.com/DynamoDS/Dynamo/pull/16631)
> * Prevented a crash in Revit caused by PathManager initialization during repeated open/close cycles. [PR](https://github.com/DynamoDS/Dynamo/pull/16642)
> * Updated the Autodesk Identity Manager link in the MessageBox to provide easier installer access. [PR](https://github.com/DynamoDS/Dynamo/pull/16645)
> * Fixed ASC schema detection in Dynamo Revit by checking if DynamoInstallDetective.dll was already loaded. [PR](https://github.com/DynamoDS/Dynamo/pull/16651)
> * Ensured that DNA inside a group correctly adds the node to the group. [PR](https://github.com/DynamoDS/Dynamo/pull/16577)
> * Fixed the pan tool to remain active until manually deactivated. [PR](https://github.com/DynamoDS/Dynamo/pull/16559)

#### PythonNet3

> * Made PythonNet3 the new default engine for Python nodes, replacing CPython3. [PR](https://github.com/DynamoDS/Dynamo/pull/16692)
Read more about this [here](https://dynamobim.org/pythonnet3-a-new-dynamo-python-to-fix-everything/)

#### .Net10 Update

> * Prepared overflow tests for Math.Floor and Math.Ceiling for .NET 10 integer casting behavior. [PR](https://github.com/DynamoDS/Dynamo/pull/16521)
> * Migrated NuGet package configuration and build targets to .NET 10.0. [PR](https://github.com/DynamoDS/Dynamo/pull/16508)
> * Resolved long resource file path issues caused by .NET 10 migration via hash-based renaming. [PR](https://github.com/DynamoDS/Dynamo/pull/16520)
> * Downgraded to .NET 10.0 Preview 5 in global.json for improved stability. [PR](https://github.com/DynamoDS/Dynamo/pull/16566)
> * Aligned dotnet-version between buildcurrent and buildmaster in binary diff workflow. [PR](https://github.com/DynamoDS/Dynamo/pull/16583)
> * Updated NuGet packaging to include .NET 8.0 and modified nuspec/csproj files. [PR](https://github.com/DynamoDS/Dynamo/pull/16525)

#### Geometry Performance Improvements

> * Geometry performance enhancements and fixes for curve splitting. [PR](https://github.com/DynamoDS/Dynamo/pull/16524)
> * Updated Dynamo geometry library to support ASM232. [PR](https://github.com/DynamoDS/Dynamo/pull/16557)
> * Updated protogeometry.config and ASM file mask to support ASM 232 and One ASM changes. [PR](https://github.com/DynamoDS/Dynamo/pull/16569)
> * Geometry performance improvements in PolySurface, PolyCurve, and Boolean nodes. [PR](https://github.com/DynamoDS/Dynamo/pull/16590)
> * Updated geometry library to target .NET Standard 2.1 and improved geometry performance for ClosestPointTo and DistanceTo. [PR](https://github.com/DynamoDS/Dynamo/pull/16632)

#### Engine Performance Improvements

> * Optimized IsAssignableFromDictionary logic to improve virtual machine execution speed. [PR](https://github.com/DynamoDS/Dynamo/pull/16593)
> * Removed use of LINQ in the hot path for DEP_Handler calls to improve virtual machine performance. [PR](https://github.com/DynamoDS/Dynamo/pull/16592)

#### QoL

> * Styled the DNA tooltip using the GenericToolTipLight style. [PR](https://github.com/DynamoDS/Dynamo/pull/16549)
> * Updated the TuneUp built-in package to version 2.0.7. [PR](https://github.com/DynamoDS/Dynamo/pull/16547)
> * Disabled sign-in functionality in no network mode. [PR](https://github.com/DynamoDS/Dynamo/pull/16550)
> * Disabled data collection agreements in no network mode. [PR](https://github.com/DynamoDS/Dynamo/pull/16534)
> * Enhanced DynamoUnits to automatically discover and use ASC schemas. [PR](https://github.com/DynamoDS/Dynamo/pull/16529)
> * Removed Panel nodes from experimental, making them permanently available. [PR](https://github.com/DynamoDS/Dynamo/pull/16518)
> * Updated LibrarieJS to version 1.0.7. [PR](https://github.com/DynamoDS/Dynamo/pull/16563)
> * Updated Magick.NET packages to version 14.8.2. [PR](https://github.com/DynamoDS/Dynamo/pull/16544)
> * Updated the analytics package to version 4.2.2.10064 with ADP SDK 6.1.4. [PR](https://github.com/DynamoDS/Dynamo/pull/16572)
> * Updated PackageManagerWizard to version 0.0.23 in DynamoCoreWpf.csproj. [PR](https://github.com/DynamoDS/Dynamo/pull/16581)
> * Updated the splash screen package version and background image. [PR](https://github.com/DynamoDS/Dynamo/pull/16596)
> * Updated the analytics package to version 4.2.2.10200. [PR](https://github.com/DynamoDS/Dynamo/pull/16605)
> * Updated pacman (PackageManagerWizard) to version 0.0.24. [PR](https://github.com/DynamoDS/Dynamo/pull/16622)
> * Updated SkiaSharp binary versions and ABOUT.txt. [PR](https://github.com/DynamoDS/Dynamo/pull/16640)
> * Centered the Package Manager Terms of Use window relative to Dynamo. [PR](https://github.com/DynamoDS/Dynamo/pull/16560)
> * Prevented toast from appearing on double-click. [PR](https://github.com/DynamoDS/Dynamo/pull/16580)
> * Removed purple syntax highlighting from Python nodes to reserve color for future AI features. [PR](https://github.com/DynamoDS/Dynamo/pull/16615)
> * Updated the IDSDK client to version 1.2.5, including IDSDK 1.15.3. [PR](https://github.com/DynamoDS/Dynamo/pull/16555)

#### API Changes

> * We have removed multiple obsoleted APIs in this major release. See [here](https://github.com/DynamoDS/Dynamo/wiki/API-Changes-in-Dynamo-4.0.0) to read more about what has been removed. 

#### Known Issues

> * When Instancing is enabled in Preferences, primitive geometry types (Circles, Ellipses, Coordinate Systems, Cuboids, and Spheres) scaled using `Geometry.Scale` nodes display at twice their actual scaled size in the background preview.
Workaround: Disable Instancing in Preferences to display these geometries at their correct size.
> * Dynamo Splash Screen is not sensitive to Windows Accessibility Text Size

### 3.6.1
#### Bug Fixes
>- Fixed an issue in the ColorRange node that caused incorrect parameter ordering when creating Color objects. The update ensures the Alpha channel is correctly passed first to the Color.ByARGB method. [PR](https://github.com/DynamoDS/Dynamo/pull/16481)
>- Fixed an issue with Node Autocomplete by updating method calls to include the DynamoViewModel parameter, ensuring the correct UI dispatcher is used during node auto-layout. [PR](https://github.com/DynamoDS/Dynamo/pull/16474)

### 3.6.0

#### Features
>- Updated connectors between two collapsed groups, ensuring they remain visible and render correctly under their proxy ports. [PR](https://github.com/DynamoDS/Dynamo/pull/16387)
>- Enabled double-clicking on a group to add a code block node to it. [PR](https://github.com/DynamoDS/Dynamo/pull/16383)
>- Added a search bar to the group context menu, allowing nodes to be added directly to the group. [PR](https://github.com/DynamoDS/Dynamo/pull/16346)
>- Added preferences and group UI controls to configure the visibility of optional input and output ports. [PR](https://github.com/DynamoDS/Dynamo/pull/16302)
>- Updated code block node output ports to display variable names and tooltips. [PR](https://github.com/DynamoDS/Dynamo/pull/16300)
>- Added middle-button handlers in WorkspaceView to toggle pan mode on press and release. [PR](https://github.com/DynamoDS/Dynamo/pull/16285)
>- Implemented autolayout to arrange nodes connected to input and output ports during Node Autocomplete. [PR](https://github.com/DynamoDS/Dynamo/pull/16286)
>- Enabled multi-line input and a vertical scrollbar in the Graph Properties Description field. [PR](https://github.com/DynamoDS/Dynamo/pull/16317)
>- Added a copy-to-clipboard button for info bubbles on nodes. [PR](https://github.com/DynamoDS/Dynamo/pull/16304)
>- Disabled Package Manager requests when Dynamo is in no-network mode. [PR](https://github.com/DynamoDS/Dynamo/pull/16238)
>- Updated documentation for the Curve Mapper node. [PR](https://github.com/DynamoDS/Dynamo/pull/16102)
>- Prevented adding null nodes and transient nodes into groups. [PR](https://github.com/DynamoDS/Dynamo/pull/16408)

#### Node Autocomplete New Experience
>- Implemented closing of the node autocomplete bar when commands such as create node, connect node, or delete node(s) are invoked. [PR](https://github.com/DynamoDS/Dynamo/pull/16384)
>- Implemented opening of the Node Autocomplete dropdown when text is input in the search field. [PR](https://github.com/DynamoDS/Dynamo/pull/16379)
>- Enabled the documentation browser to open from the Node Autocomplete flyout. [PR](https://github.com/DynamoDS/Dynamo/pull/16370)
>- Optimized graph execution during Node Autocomplete operations. [PR](https://github.com/DynamoDS/Dynamo/pull/16374)
>- Improved memory usage and UI performance by reusing the Node Autocomplete window. [PR](https://github.com/DynamoDS/Dynamo/pull/16359)
>- Implemented pausing of workspace commands during new Node Autocomplete operations using the floating menu and excluded them from the Undo-Redo history. [PR](https://github.com/DynamoDS/Dynamo/pull/16366)
>- Added placeholders and user messaging for cases where no Node Autocomplete recommended nodes are available. [PR](https://github.com/DynamoDS/Dynamo/pull/16367) and [PR](https://github.com/DynamoDS/Dynamo/pull/16354)
>- Implemented delayed node execution until a solution is accepted when Node Autocomplete is initiated from input ports. [PR](https://github.com/DynamoDS/Dynamo/pull/16348)
>- Added autofocus and improved dropdown handling to the Node Autocomplete search bar, including auto-selection of the first filtered item. [PR](https://github.com/DynamoDS/Dynamo/pull/16336)
>- Implemented node search functionality in the new Node Autocomplete flyout. [PR](https://github.com/DynamoDS/Dynamo/pull/16281)
>- Added a fallback mechanism to use local node help documentation when Node Autocomplete recommended nodes are unavailable. [PR](https://github.com/DynamoDS/Dynamo/pull/16299)
>- Added a toast notification when double-clicking a port to guide users to use the new sparkle icon for Node Autocomplete. [PR](https://github.com/DynamoDS/Dynamo/pull/16289)
>- Introduced a toggle in the Preferences menu to enable or disable the new Node Autocomplete flyout. [PR](https://github.com/DynamoDS/Dynamo/pull/16284)
>- Introduced a transient connector state to support preview functionality during Node Autocomplete operations. [PR](https://github.com/DynamoDS/Dynamo/pull/16247)
>- Moved the Node Autocomplete recommended nodes call to a background thread and added a loading state flag to toggle between a spinner stripe and the search results UI. [PR](https://github.com/DynamoDS/Dynamo/pull/16265)
>- Added an inline search box to the Node Autocomplete combo UI. [PR](https://github.com/DynamoDS/Dynamo/pull/16256)
>- Added keyboard navigation in the new Node AutoComplete bar. [PR](https://github.com/DynamoDS/Dynamo/pull/16237)
>- Reconfigured preference settings for the new Node Autocomplete. [PR](https://github.com/DynamoDS/Dynamo/pull/16230)
>- Added a transient node type to display Node Autocomplete node previews before committing a result. [PR](https://github.com/DynamoDS/Dynamo/pull/16168) and [PR](https://github.com/DynamoDS/Dynamo/pull/16182)

#### Performance Enhancements
>- Enhanced custom node loading performance by caching custom node metadata and simplifying JSON parsing logic for DYFs, resulting in 2x faster custom node package load times on average. [PR](https://github.com/DynamoDS/Dynamo/pull/16273)
>- Updated the default backup interval from 1 minute to 5 minutes. [PR](https://github.com/DynamoDS/Dynamo/pull/16358)
>- Applied low-quality bitmap scaling to default and dynamic node icons to reduce rendering overhead. [PR](https://github.com/DynamoDS/Dynamo/pull/16285)
>- Delayed creation of preview bubbles on mouse enter and canceled it on mouse leave to minimize unnecessary triggering of preview bubbles. [PR](https://github.com/DynamoDS/Dynamo/pull/16285)
>- Improved rendering performance of large graphs with annotations by approximately 7%. [PR](https://github.com/DynamoDS/Dynamo/pull/16252)
>- Removed legacy port-hover cursor logic to streamline mouse movement handling and improve performance. [PR](https://github.com/DynamoDS/Dynamo/pull/16311)
>- Converted the Dynamo NodeView and Port controls to code-only implementations to improve loading performance and reduce memory usage. [PR](https://github.com/DynamoDS/Dynamo/pull/16188)
>- Optimized workspace closing to reduce resource leakage and improve load times. [PR](https://github.com/DynamoDS/Dynamo/pull/16201)
>- Optimized recent file management in Dynamo by reducing unnecessary full list refreshes. [PR](https://github.com/DynamoDS/Dynamo/pull/16197)
>- Fixed memory leaks in connectors and node views. [PR](https://github.com/DynamoDS/Dynamo/pull/16198)
>- Limited dynamic port size calculations to Code Block nodes, improving general node load times by an average of 16%. [PR](https://github.com/DynamoDS/Dynamo/pull/16184)
>- Replaced all node views with rendered bitmaps for over 150 nodes on the canvas and applied a fixed zoom scale to improve graph rendering performance. [PR](https://github.com/DynamoDS/Dynamo/pull/16174)
>- Improved graph load time by 20–25% in headless contexts, such as Dynamo Player, DynamoCLI, and Dynamo as a Service, by caching node category names. [PR](https://github.com/DynamoDS/Dynamo/pull/16151)


#### Bug Fixes
>- Hid the Node Autocomplete marker when zoomed out significantly. [PR](https://github.com/DynamoDS/Dynamo/pull/16382)
>- Fixed an issue where the Save operation after Save-As reverted node GUIDs to their original state. [PR](https://github.com/DynamoDS/Dynamo/pull/16365)
>- Disabled the "o" hotkey for ungrouping when the group context menu search bar is focused. [PR](https://github.com/DynamoDS/Dynamo/pull/16369)
>- Removed an extra right margin that caused group names to be cut off. [PR](https://github.com/DynamoDS/Dynamo/pull/16369)
>- Ensured that undoing a wire move with connector pins correctly restores the pins. [PR](https://github.com/DynamoDS/Dynamo/pull/16331)
>- Enabled forcing a full recalculation of formulas when loading Excel files using OpenXML nodes. [PR](https://github.com/DynamoDS/Dynamo/pull/16352)
>- Fixed issues with notification popup window focus and mouse hover interactions. [PR](https://github.com/DynamoDS/Dynamo/pull/16321)
>- Fixed localization of all deprecated node warnings using IsObsolete attribute messages. [PR](https://github.com/DynamoDS/Dynamo/pull/16292)
>- Fixed incorrect pop-up placement for input and output ports. [PR](https://github.com/DynamoDS/Dynamo/pull/16147)
>- Fixed inaccurate pop-up placement for input nodes within collapsed groups. [PR](https://github.com/DynamoDS/Dynamo/pull/16263)
>- Fixed an issue where the workspace appeared to enter an unsaved state when opening large graphs. [PR](https://github.com/DynamoDS/Dynamo/pull/16262)
>- Changed the Node Autocomplete popup to a window to prevent it from staying on top of other windows. [PR](https://github.com/DynamoDS/Dynamo/pull/16208)
>- Ensured that the Custom Selection node retains both content and selected item when copied. [PR](https://github.com/DynamoDS/Dynamo/pull/16202)
>- Fixed an issue in the Data.OpenXMLImportExcel node that caused issues when empty rows were present. [PR](https://github.com/DynamoDS/Dynamo/pull/16185)
>- Handled a crash that occurred when hovering over in-canvas search results while typing. [PR](https://github.com/DynamoDS/Dynamo/pull/16177)
>- Fixed an issue in chart nodes where the Resize handle overlapped with the Preview icon. [PR](https://github.com/DynamoDS/Dynamo/pull/16142)
>- Fixed a bug where in case when max recent files was reached, removing the last item would throw an error. [PR](https://github.com/DynamoDS/Dynamo/pull/16412)
>- Fixed a bug where Python engine references in workspace references were lost on restarting Dynamo. [PR](https://github.com/DynamoDS/Dynamo/pull/16390)
>- Fixed an issue with the `with` statement in Python to enable disposing .NET `IDisposable` types similar to .NET `using` statements.

#### Shipped File Changes
>- Removed geometry library (LibG) localization files, `libg.po` and `libg.mo`:
In the new Dynamo Core package, these are present only in the `en-US` folder. 
>- Removed `InPorts.xaml` and `OutPorts.xaml` files from the folder in `...\UI\Themes\Modern` and from the DynamoCore package in `lib\net8.0\UI\Themes\Modern\`
>- Added new DLLs: 
13 new DynamoServices.resources.dll files added for the following languages: `cs-CZ`, `de-DE`, `en-US`, `es-ES`, `fr-FR`, `it-IT`, `ja-JP`, `ko-KR`, `pl-PL`, `pt-BR`, `ru-RU`, `zh-CN`, `zh-TW`.

#### Node and API Changes
>- Deprecated `Mesh.ByVerticesAndIndices` and renamed to `Mesh.ByPointsIndices`
>- Deprecated `Mesh.ByPointsFaceIndices` and renamed to `Mesh.ByPointsIndexGroups`
>- Deprecated Node Autocomplete APIs in favor of a new Node Autocomplete extension [PR](https://github.com/DynamoDS/Dynamo/pull/16123)
> >- `NodeAutoCompleteSearchControl `
> >- `NodeAutoCompleteSearchViewModel `
> >- `NodeSearchElementViewModel.CreateAndConnectCommand`

### 3.5.2

#### Bug Fixes
>- Fix a crash that Lucene utility disposal could sometimes crash Dynamo [PR](https://github.com/DynamoDS/Dynamo/pull/16175)
>- Fix an issue that CER reporting from 3.5.1 not reporting the right Dynamo build version.

### 3.5.1

#### Bug Fixes
>- Fix an assembly load issue for DynamoRevit internal package.
>- Fixed the problem with the Data.OpenXMLImportExcel node sending the exception "Object reference not set to an instance of an object.".
>- Fixed some bugs found when using the node Data.OpenXMLExportExcel.
>- Fixed PolyCurve.ByThickeningCurveNormal for thickness parameter to honor geometry scaling factor.

#### Improvements
>- Chart nodes are now resizable, with improved cursor behavior and layout adjustments to prevent overlap between the resize thumb and preview icon.
>- Added a frozen icon to groups with tooltip and click-to-unfreeze functionality, visible when both zoomed-in and zoomed-out.

##### Curvemapper node updates:
>- Users can now undo changes in the Curve Mapper node.
>- New info message bubble to inform users if any Y values are outside the domain.
>- Curve Mapper now generates a consolidated warning message based on its input values.
>- Allow curve mapper input ports to participate in node type match node autocomplete.
>- When the user copies the Curve Mapper node, the following state is now correctly preserved:
>     - The selected curve type
>     -	The control points for the selected curve
>     -	The lock state of the node
>     -	The node size

### 3.5.0

#### New Nodes
With this release we have added 4 new nodes to support various new use-cases:
>- Added new `GroupBySimilarity` node along with related help documentation and sample graphs [PR](https://github.com/DynamoDS/Dynamo/pull/16034)
>   - This node can be used to group a list of items by similarity
>   - The user can choose to consider adjacency as well as a tolerance level while grouping items
>- Added new `CurveMapper` node along with related help documentation and sample graphs [PR](https://github.com/DynamoDS/Dynamo/pull/15863)
>   - This node can be used to redistribute a list of numbers along a curve equation.
>   - The following curve equations are available in the node:
>       - Linear / Bezier / Sine / Cosine / Parabola / Perlin Noise / Gaussian / Square Root / Power
>- Added new Trim `PanelSurfaceBoundaryCondition` node along with related help documentation and sample graphs [PR](https://github.com/DynamoDS/Dynamo/pull/15979)
>- Added new `ReplaceItemAtIndices` node along with related help documentation and sample graphs [PR](https://github.com/DynamoDS/Dynamo/pull/15805)
>   - This node can be used to replace multiple indices in a list with a value

#### Package Manager Improvements
We have added new package publish experience and multiple improvements for package authors:
>- Dynamo users can now experience a new & revamped Package Publish workflow in Dynamo, it has now been updated to a wizard style component [PR](https://github.com/DynamoDS/Dynamo/pull/15880)
>   - Included a step in the wizard to add compatibility information for a package while publishing [PR](https://github.com/DynamoDS/Dynamo/pull/15682)
>   - Updated the Package Manager documentation to include updated workflows [PR](https://github.com/DynamoDS/Dynamo/pull/15879)
>- Improved parsing and compatibility of user-provided Dynamo/Host versions [PR](https://github.com/DynamoDS/Dynamo/pull/15682)
>- Reduced latency between publishing a package and having it available to use inside Dynamo to 1-2 minutes. (down from 15 minutes)

#### Stability Improvements
As always, with this release we have multiple fixes to make Dynamo more stable:
>- Fixed an issue in Dynamo where a connector action was causing a crash [PR](https://github.com/DynamoDS/Dynamo/pull/15983)
>- Fixed an issue in Dynamo where a using First() was causing a crash, replaced it with >- >- FirstOrDefault() [PR](https://github.com/DynamoDS/Dynamo/pull/15958)
>- Fixed an issue in Dynamo as per the CER crash report by catching the exception from DynamoMessageBox [PR](https://github.com/DynamoDS/Dynamo/pull/15850)
>- Fixed an issue in Dynamo where moving nested groups caused a crash [PR](https://github.com/DynamoDS/Dynamo/pull/15876)
>- Fixed an issue in Dynamo as per the CER crash report for exceptions while opening the file dialog box [PR](https://github.com/DynamoDS/Dynamo/pull/15841)
>- Fixed an issue in Dynamo that caused a crash when placing a node after an undo operation using DNA [PR](https://github.com/DynamoDS/Dynamo/pull/15842)
>- Fixed an issue in Dynamo as per the CER crash report regarding ConnectorViewModel [PR](https://github.com/DynamoDS/Dynamo/pull/15816)
>- Fixed an issue in Dynamo that would crash the app during an undo operation [PR](https://github.com/DynamoDS/Dynamo/pull/15812)
>- Stabilized multiple tests [PR](https://github.com/DynamoDS/Dynamo/pull/15779)
>- Fixed flaky tests [PR](https://github.com/DynamoDS/Dynamo/pull/15680)
>- Fixed an issue in Dynamo by handling exceptions thrown by the WebView2 initialization [PR](https://github.com/DynamoDS/Dynamo/pull/15685)
>- Fixed an issue in Dynamo where the array was assumed to always have non-null values [PR](https://github.com/DynamoDS/Dynamo/pull/15772)
>- Fixed an issue in Dynamo where a non-styled infobubble would cause a crash [PR](https://github.com/DynamoDS/Dynamo/pull/15707)
>- Fixed an issue in Dynamo where removing custom nodes with identical names would cause a crash [PR](https://github.com/DynamoDS/Dynamo/pull/15694)
>- Fixed an issue in Dynamo where opening file paths that include archived locations would crash [PR](https://github.com/DynamoDS/Dynamo/pull/15851)

#### Performance
We have made some improvements to Dynamo performance, much more to come:
>- Introduced a node count threshold to toggle opacity fade animations on zoom [PR](https://github.com/DynamoDS/Dynamo/pull/15764)
>- Improved graph opening times and reduced reflection calls [PR](https://github.com/DynamoDS/Dynamo/pull/15761)
>- Improved UI responsiveness to some extent when performing node searches [PR](https://github.com/DynamoDS/Dynamo/pull/15773)
>- Restored search performance improvement [PR](https://github.com/DynamoDS/Dynamo/pull/15789)
>- Improved IronPython2 code completion performance [PR](https://github.com/DynamoDS/Dynamo/pull/15731)
>- Improved trace reconciliation performance [PR](https://github.com/DynamoDS/Dynamo/pull/15725)

#### Bug Fixes
A lot of bugs fixed, as we keep fixing more in every release:
>- Fixed multiple globalization and UI adjustments [PR](https://github.com/DynamoDS/Dynamo/pull/16020)
>- Fixed a bug where Dynamo window was not visible since it's last saved location was on an external display that is currently not available [PR](https://github.com/DynamoDS/Dynamo/pull/15904)
>- Fixed a bug where inserting a sample graph from the help documentation created a group with incorrect name [PR](https://github.com/DynamoDS/Dynamo/pull/15939)
>- Fixed the issue where inserting groups from the help documentation should have the correct name [PR](https://github.com/DynamoDS/Dynamo/pull/15910)
>- Fixed a bug where the Shortcut buttons would blink when run mode was set to periodic mode [PR](https://github.com/DynamoDS/Dynamo/pull/15919)
>- Fixed a bug where deleting nodes from a group with pins and nodes would leave an empty group with just the pins in it [PR](https://github.com/DynamoDS/Dynamo/pull/15934)
>- Fixed a bug where publishing a new version of a package reflected incorrect version number [PR](https://github.com/DynamoDS/Dynamo/pull/15914)
>- Disallowed empty groups with pins [PR](https://github.com/DynamoDS/Dynamo/pull/15915)
>- Fixed a bug where opening a file from the home page won't consider if the currently open workspace had unsaved changes [PR](https://github.com/DynamoDS/Dynamo/pull/15870)
>- Fixed a bug where the Python node script editor displays the wrong script when closed as unsaved and then re-opened [PR](https://github.com/DynamoDS/Dynamo/pull/15875)
>- Fixed a bug with the auto layout for group nodes with external connections and pins [PR](https://github.com/DynamoDS/Dynamo/pull/15874)
>- Fixed a bug with the frozen state to reflect incorrect downstream nodes status [PR](https://github.com/DynamoDS/Dynamo/pull/15871)
>- Fixed a bug with Install to Folder option in package manager that now installs a package to the selected folder [PR](https://github.com/DynamoDS/Dynamo/pull/15826)
>- Fixed a bug where a custom node could not be added to it's own workspace [PR](https://github.com/DynamoDS/Dynamo/pull/15783)
>- Fixed a bug where adding an underscore("_") or dash("-") characters to Notes would display incorrect results [PR](https://github.com/DynamoDS/Dynamo/pull/15762)
>- Fixed a bug with Watch nodes where a corrupted serialized size would cause issues rendering it correctly in the workspace [PR](https://github.com/DynamoDS/Dynamo/pull/15755)
>- Fixed a bug with locale CLI argument `-l` locale argument to override user language preferences [PR](https://github.com/DynamoDS/Dynamo/pull/15739)
>- Fixed a bug where group UI controls become invisible after a certain group colors was applied [PR](https://github.com/DynamoDS/Dynamo/pull/15684)

#### Quality of Life Updates
We have improved and updated multiple components in Dynamo to make our users experience better.
>- Updated OOTB TuneUp to latest version with multiple fixes [PR](https://github.com/DynamoDS/Dynamo/pull/15712) [PR](https://github.com/DynamoDS/Dynamo/pull/16026)
>- Added and updated the missing documentation for multiple nodes [PR](https://github.com/DynamoDS/Dynamo/pull/16011)
>- Added analytics tracking for file operations [PR](https://github.com/DynamoDS/Dynamo/pull/15889)
>- Added a toast notification when exporting workspace as images [PR](https://github.com/DynamoDS/Dynamo/pull/15981)
>- Enabled source level localization in Dynamo [PR](https://github.com/DynamoDS/Dynamo/pull/15747)
>- Updated the paneling node icons [PR](https://github.com/DynamoDS/Dynamo/pull/15957)
>- Improved the Dynamo Home sidebar width by limiting its size and preserving it across Dynamo sessions [PR](https://github.com/DynamoDS/Dynamo/pull/15956) [PR](https://github.com/DynamoDS/DynamoHome/pull/42)
>- Ensured reopening the Python editor will restore the editor window [PR](https://github.com/DynamoDS/Dynamo/pull/15931)
>- Enabled clipboard copy for preview bubbles and watch nodes [PR](https://github.com/DynamoDS/Dynamo/pull/15844)
>- Updated LibG package reference [PR](https://github.com/DynamoDS/Dynamo/pull/15952)
>- Updated the Dynamo Sandbox icon to be higher resolution [PR](https://github.com/DynamoDS/Dynamo/pull/15954)
>- Added analytics to measure graph execution time [PR](https://github.com/DynamoDS/Dynamo/pull/15902)
>- Added a preference setting to remove the default group description text [PR](https://github.com/DynamoDS/Dynamo/pull/15885)
>- Added the ability to freeze groups for users [PR](https://github.com/DynamoDS/Dynamo/pull/15942)
>- Updated inconsistencies in the `Core.Math.dyn` sample file [PR](https://github.com/DynamoDS/Dynamo/pull/15893)
>- Updated the unclear note of the `Code Block` node in the Code Blocks sample [PR](https://github.com/DynamoDS/Dynamo/pull/15892)
>- Cleaned up the dependency graph from old nodes [PR](https://github.com/DynamoDS/Dynamo/pull/15869)
>- Restored the UI change in the group context menu [PR](https://github.com/DynamoDS/Dynamo/pull/15898)
>- Adjusted the warning bar in the workspace view extension [PR](https://github.com/DynamoDS/Dynamo/pull/15899)
>- Updated the copyright year for Dynamo to 2025 [PR](https://github.com/DynamoDS/Dynamo/pull/15881)
>- Updated the unclear note of the `Code Block` node in the Strings sample [PR](https://github.com/DynamoDS/Dynamo/pull/15891)
>- Attempted to fix the NuGet pack for the multi-targeted package [PR](https://github.com/DynamoDS/Dynamo/pull/15887)
>- Made the access token accessible to all package authors using a static method [PR](https://github.com/DynamoDS/Dynamo/pull/15868)
>- Allowed tests to run against ASM231 [PR](https://github.com/DynamoDS/Dynamo/pull/15848)
>- Updated the About Box content to move the license information to an online file [PR](https://github.com/DynamoDS/Dynamo/pull/15846)
>- Updated the Color Range Node to show input ports with default values [PR](https://github.com/DynamoDS/Dynamo/pull/15715)
>- Added the IDSDK missing message when users try to sign in from the splash screen [PR](https://github.com/DynamoDS/Dynamo/pull/15845)
>- Improved the auto-complete auto layout [PR](https://github.com/DynamoDS/Dynamo/pull/15864)
>- Fixed the Lucene performance regression [PR](https://github.com/DynamoDS/Dynamo/pull/15859)
>- Updated ActionDebouncer class to support tests with no sync context [PR](https://github.com/DynamoDS/Dynamo/pull/15804)
>- Improved the UX when IDSDK is not installed on a system running Dynamo [PR](https://github.com/DynamoDS/Dynamo/pull/15799)
>- Updated the Insert Graph window title [PR](https://github.com/DynamoDS/Dynamo/pull/15788)
>- Improved UX when IDSDK is not installed on a system running Dynamo [PR](https://github.com/DynamoDS/Dynamo/pull/15790)
>- Disabled Close Button on SplashScreen to prevent orphaning Dynamo processes [PR](https://github.com/DynamoDS/Dynamo/pull/15756)
>- Flushed dispatcher after node manipulation fixture [PR](https://github.com/DynamoDS/Dynamo/pull/15769)
>- Applied fixes from PythonNet3 [PR](https://github.com/DynamoDS/Dynamo/pull/15774)
>- Improved python editor auto complete by fixing the string type regex [PR](https://github.com/DynamoDS/Dynamo/pull/15770)
>- Added ASC install path to system path [PR](https://github.com/DynamoDS/Dynamo/pull/15717)
>- Implemented a single dialog for download consent across different compatibility cases [PR](https://github.com/DynamoDS/Dynamo/pull/15754)
>- Fixed Dynamo losing focus [PR](https://github.com/DynamoDS/Dynamo/pull/15758)
>- Improved dictionary previews by adding support for more types [PR](https://github.com/DynamoDS/Dynamo/pull/15750)
>- Marked Excel Interop Nodes as obsolete [PR](https://github.com/DynamoDS/Dynamo/pull/15743)
>- Updated Geometry.IsAlmostEqualTo sample [PR](https://github.com/DynamoDS/Dynamo/pull/15738)
>- Added memory logging during UI tests [PR](https://github.com/DynamoDS/Dynamo/pull/15746)
>- Added dispatcher ops count logs after every test [PR](https://github.com/DynamoDS/Dynamo/pull/15735)
>- Updated string nodes to be resizable [PR](https://github.com/DynamoDS/Dynamo/pull/15719)
>- Improved placement of wire besides input ports when the group is in collapsed state [PR](https://github.com/DynamoDS/Dynamo/pull/15697)
>- Improved characters displayed when user is on Windows OS with Chinese locale in use [PR](https://github.com/DynamoDS/Dynamo/pull/15699)
>- Updated home button with pinned Z-Index [PR](https://github.com/DynamoDS/Dynamo/pull/15702)
>- Improved snapping tolerance for wires and pins when interacting with wires [PR](https://github.com/DynamoDS/Dynamo/pull/15683)
>- Improved placement of UI pop-up for input nodes in collapsed group mode [PR](https://github.com/DynamoDS/Dynamo/pull/15696)
>- Improved home button behavior when library size is reduced, making it stick to its position [PR](https://github.com/DynamoDS/Dynamo/pull/15692)
>- Improved stray help documents filenames in infobubbles and removed dangling references to non-existent help documents [PR](https://github.com/DynamoDS/Dynamo/pull/15688)
>- Improved package tour terms of use step [PR](https://github.com/DynamoDS/Dynamo/pull/15681)

#### Known Issues
>- Some test binaries are excluded from Dynamo delivery [PR](https://github.com/DynamoDS/Dynamo/pull/15637)
>   - FFITarget.dll, Type: Assembly
>   - nunit.engine.api.dll, Type: Assembly
>   - nunit.engine.core.dll, Type: Assembly
>   - nunit.engine.dll, Type: Assembly
>   - nunit.framework.dll, Type: Assembly
>- Following Excel Interop Nodes have been obsoleted [PR](https://github.com/DynamoDS/Dynamo/pull/15743):
>   - ReadExcelFile 
>   - GetWorksheetsFromExcelWorkbook
>   - GetExcelWorksheetByName
>   - GetDataFromExcelWorksheet
>   - WriteDataToExcelWorksheet
>   - AddExcelWorksheetToWorkbook
>   - NewExcelWorkbook
>   - SaveAsExcelWorkbook
>   - ReadFromFile
>   - WriteToFile
>   - ImportExcel
>   - ExportToExcel
>- When adding compatibility info using the new Package Publish Wizard, the sub-menus for versions may render some UI glitch.
>- Package Manager Publish workflow may not correctly populate the node library status when publishing a new version of a package. This can happen in specific edge cases when an assembly that is marked as a node library has a different assembly name from its file name.
>- Multiple resource binaries (*.resources.dll) which were previously part of the project have been removed since we are now using Source Level Localization.
>- Curve Mapper node may show all curves as standalone nodes in search

### 3.4.2
#### Bug Fixes 
>- Fix a bug where with No-Network Mode enabled some network calls were made to fetch known hosts for Package Manager [PR](https://github.com/DynamoDS/Dynamo/pull/15809)

### 3.3.1 [Obsolete]
#### Security Fixes 
>- Updated RestSharp as a dependency to Dynamo from v108 to v112. Any package sharing the same dependency may want to update as well to be in parity with Dynamo 3.3.1+. However, the update is non-breaking since the signatures are the same, but v110 is not binary compatible with previous versions (For more info [see here](https://restsharp.dev/docs/v110/changelog/)).

### 3.4.1
#### Bug Fixes
>- Fix a known issue from 3.4.0 release where Dynamo packages with individual compatible versions set as 3.4 or a range with max set to version 3.4 would show as incompatible [PR](https://github.com/DynamoDS/Dynamo/pull/15682)
>- Fix a known issue from 3.4.0 that Home icon has the wrong behavior when the library width is reduced [PR](https://github.com/DynamoDS/Dynamo/pull/15692)
>- Fix a known issue from 3.4.0 where removing custom nodes with identical names may cause crash [PR](https://github.com/DynamoDS/Dynamo/pull/15694)
>- Fix a known issue from 3.4.0 where switching between units on `Convert by Units` node may cause Dynamo to crash [PR](https://github.com/DynamoDS/Dynamo/pull/15707)

### 3.4.0
#### User Enhancements
- As a Dynamo user, I want to install a package that I know will work for my specific environment.
>- Dynamo PackageManager client could display compatibility data defined by package author from PackageManager website and future version of Dynamo
>- Introduce an optional syntax to allow package authors to specify version compatibly data for their packages.
>- Dynamo users can see in the package manager search UI or package details panel compatibly info. [PR](https://github.com/DynamoDS/Dynamo/pull/15522) [PR](https://github.com/DynamoDS/Dynamo/pull/15578)
>- Dynamo user can understand if the install button is installing the latest vs a specific version chosen based on compatibility. 
>- Dynamo user can click install and get the version of the package that will work for their environment.
>- Dynamo user can filter among packages in different compatible states. [PR](https://github.com/DynamoDS/Dynamo/pull/15603)

- As a Dynamo user, I want to use Dynamo profiler - TuneUp view extension OOTB
>- TuneUp is available for use OOTB and delivered as part of Dynamo under Dynamo\Built-In Packages\packages [PR](https://github.com/DynamoDS/Dynamo/pull/15526) [PR](https://github.com/DynamoDS/Dynamo/pull/15536)
>- Dynamo user using Dynamo 3.4 release would be able to control built-in package loading by leveraging Preferences Panel
>- TuneUp is set to Show groups of nodes by default
>- TuneUp would work on Graph set to run in Periodic mode [PR](https://github.com/DynamoDS/TuneUp/pull/73)
>- TuneUp would work in both DynamoRevit and DynamoC4D context
>- Dynamo user can distinguish renamed nodes v.s. other nodes and check their original names
>- Dynamo user can sort nodes by name or execution time
>- Dynamo user can click on group or node to zoom to fit the selected content [PR](https://github.com/DynamoDS/TuneUp/pull/61/)
>- If both the OOTB version and the package version of TuneUp exist,
> >- the loading sequence is determined by package loading sequence from Preferences
> >- Downloading the same version or other version of TuneUp on PackageManager will give user proper warning

- As a Dynamo user I want to use meshtoolkit functionality OOTB 
>- Meshtoolkit nodes are now available to use OOTB and delivered as part of Dynamo [PR](https://github.com/DynamoDS/Dynamo/pull/15586) [PR](https://github.com/DynamoDS/Dynamo/pull/15505)
>- Icons are available for all mesh nodes [PR](https://github.com/DynamoDS/Dynamo/pull/15498)
>- Node help documentation files are available for all new mesh nodes [PR](https://github.com/DynamoDS/Dynamo/pull/15588)
>- Mesh nodes precision message is unclear
>- Mesh nodes are available now from ML Autocomplete suggestions

- As a Dynamo Package author, I want to update package version information from website
>- Introduce a compatibility syntax to allow package authors to specify version compatibly data for their packages.
>- Package authors can login and check `my packages`
>- Package authors can edit some metadata for existing published packages (ie update the description and compatibility info) on the Package Manager website

- Improved PythonNet 3 backed Python engine
>- Operator overloading does not function in PythonNet 2.5 but works now in PythonNet 3
>- PythonInt to BigInt conversion is working now in PythonNet 3 
>- Python enums returned from a Python node end up as Enums in .Net/Dynamo instead of integers (as they used to) now in PythonNet 3
>- Fix Interface method inheritance
>- Reimplement PySeq to .Net List conversion
>- Reimplement ModuleObject improvements
>- Reimplement support for calling .net extension methods
>- Reimplement ModuleObject improvements: Don't stop pre-loading when loading names from a namespace fails
>- PythonNet 3 engine does not include common Python libraries out-of-the-box
>- Fixed a bug where line number of Python errors missing
>- In PythonNet3, error when .Net property returns None (null)
>- Fixed a bug where string .Contains .Net method returns 1 instead of true
>- Fixed a bug where first time running PythonNet3 engine gives warning


- Quality of life improvements
>- Dynamo user can now enjoy clearer TSpline nodes descriptions so that they have better understanding of the purposes of them
>- Dynamo user can now enjoy more properly handled infinity value in Dynamo [PR](https://github.com/DynamoDS/Dynamo/pull/15517)
>- Dynamo user can now launch Dynamo homepage website from such menu option under Help menu [PR](https://github.com/DynamoDS/Dynamo/pull/15469)
>- Dynamo Player user selecting a large number of Revit elements can check the list of element ids selected to more clearly match the element count.[PR](https://github.com/DynamoDS/Dynamo/pull/15366) [PR](https://github.com/DynamoDS/DynamoRevit/pull/3080)
>- Dynamo user can now switch between current workspace and Dynamo home seamlessly [PR](https://github.com/DynamoDS/Dynamo/pull/15541)
>- Dynamo user can now check Dynamo version and host version mapping clarifications in [Dynamo Primer2](https://primer2.dynamobim.org/a_appendix/host-integration-map)
>- Dynamo user can now access a drop-down on Dynamo Home page to show Sample Graph folder and Sample Dataset [PR](https://github.com/DynamoDS/Dynamo/pull/15449)
>- Dynamo user can now add pin to groups so moving group will move pins attached to connectors [PR](https://github.com/DynamoDS/Dynamo/pull/15452) [PR](https://github.com/DynamoDS/Dynamo/pull/15489)[PR](https://github.com/DynamoDS/Dynamo/pull/15534)
>- Dynamo user can now enjoy improved node and package search in a way that has better results for entries with empty space [PR](https://github.com/DynamoDS/Dynamo/pull/15473)
>- Dynamo user can now use Dynamo with Autodesk 2026 product family. [PR](https://github.com/DynamoDS/Dynamo/pull/15506)
>- Dynamo user can now access updated unit node based on Forge Units schema [PR](https://github.com/DynamoDS/Dynamo/pull/15512)
>- Dynamo user can now preserve information regarding python engine package and version when used in a graph [PR](https://github.com/DynamoDS/Dynamo/pull/15535)
>- Dynamo user can now access update splash screen image for Dynamo 3.4 release and beyond[PR](https://github.com/DynamoDS/Dynamo/pull/15616)



#### Bug Fixes
>- Fixed a bug where the "Show Connectors" feature fails to register newly placed nodes. If the 'Hide Connectors' feature is enabled, any new node placed must also have their wires turned off. [PR](https://github.com/DynamoDS/Dynamo/pull/13170)
>- Fixed a bug where turning off "Show Connectors" doesn't keep them off when file is reopened even though setting still says they are off [PR](https://github.com/DynamoDS/Dynamo/pull/15509)
>- Fixed a bug where number node converts 1 or 2 decimal values to integers when reopening script in Swedish culture computers. [PR](https://github.com/DynamoDS/Dynamo/pull/15587)
>- Fixed a bug where dash in the middle of a sentence in a note popup editor also converted to bullet [PR](https://github.com/DynamoDS/Dynamo/pull/15583)
>- Fixed a bug where warning text was not selectable so that user could copy paste content from node states to search for the cause. [PR](https://github.com/DynamoDS/Dynamo/pull/15559)
>- Fixed a bug where copy-paste text to node library search would copy the currently selected node on canvas as well [PR](https://github.com/DynamoDS/Dynamo/pull/15523)
>- Fixed a bug where node help example files are missing for several nodes [PR](https://github.com/DynamoDS/Dynamo/pull/15634)
>- Fixed a bug where Dynamo crashes upon exporting results if the destination file is open [PR](https://github.com/DynamoDS/Dynamo/pull/15545)
>- Fixed a bug where search in library gives empty results when searching for nodes with special characters [PR](https://github.com/DynamoDS/Dynamo/pull/15513)
>- Fixed a bug where user not able to add new lines to package description [PR](https://github.com/DynamoDS/Dynamo/pull/15585)
>- Fixed a bug where zero touch and UI nodes from package do not show purple overlay when zoomed out [PR](https://github.com/DynamoDS/Dynamo/pull/15532)
>- Fixed a bug where scale factor serialized in graph would change when loading in Civil3D [PR](https://github.com/DynamoDS/Dynamo/pull/15589)


#### Stability Fixes
>- Fixed an issue that Dynamo may crash when using Cleanup Node Layout (Ctrl +L) in a graph that has pinned connectors.[PR](https://github.com/DynamoDS/Dynamo/pull/15495)
>- Fixed an issue that Dynamo may crash during layout cleanup mechanism [PR](https://github.com/DynamoDS/Dynamo/pull/15575)


#### Security Fixes 

#### Known Issues
>- Dynamo packages with individual compatible versions set as 3.4 or a range with max set to version 3.4 would show as incompatible, this has been fixed in 3.5 beta builds and may be included in future hotfix release.
>- TuneUp is still missing localization and it will be available in a future release
>- Updated RestSharp as a dependency to Dynamo from v108 to v112. Any package sharing the same dependency will need to update as well to be compatible with Dynamo 3.4+ because there is API breaking changes for RestSharp in between.
- Binary changes
>- TuneUp profiler under Built-In Packages\packages\TuneUp
>- New files under `\libg_231_0_0\asm_deps` - these can be safely ignored by dynamo core clients and integrators.
>- removing custom nodes with identical names may cause crash
>- Home icon has the wrong behavior when the library width is reduced
>- Switching between units on `Convert by Units` node may cause Dynamo to crash
>- Arrow key navigation for watch node displaying lists are not working in this particular version but fixed in 3.5 daily builds

### 2.16.4
#### Bug Fixes (backported from newer versions) [PR](https://github.com/DynamoDS/Dynamo/pull/15499)
* Handle null values in watch node or preview bubbles [PR](https://github.com/DynamoDS/Dynamo/pull/13855)
* Close Preferences' toast notification when Dynamo closes [PR](https://github.com/DynamoDS/Dynamo/pull/14317)
* Fix for Packages tour (preventing crash). [PR](https://github.com/DynamoDS/Dynamo/pull/14338)
* Fix a bug where ghost warnings were displayed in zoomed out graph even after resolving them [PR](https://github.com/DynamoDS/Dynamo/pull/13820)
* Fix crash by adding null check for note view loaded. [PR](https://github.com/DynamoDS/Dynamo/pull/13908)
* Fix a crash when removing item from package publish list [PR](https://github.com/DynamoDS/Dynamo/pull/14314)
* Fix groups loose associations with notes and nested groups when a custom node is created - Fix crash when undoing a group to group addition. [PR](https://github.com/DynamoDS/Dynamo/pull/14220)
* Fix a bug where Data.OpenXMLImport node is sometimes bringing in Data, sometimes Formulas [PR](https://github.com/DynamoDS/Dynamo/pull/13647)
* Fix a crash `List.AllIndicesOf` node that used to crash as soon as the checked list has any null entry [PR](https://github.com/DynamoDS/Dynamo/pull/13773)
* Fix a hang on startup caused by analytics [PR](https://github.com/DynamoDS/Dynamo/pull/15560)
#### Bug Fixes (part of unreleased 2.16.3)
* Sign additional dlls. [PR](https://github.com/DynamoDS/Dynamo/pull/15105)
* Update LaunchDarkly.Logging to fix signature timestamp [PR](https://github.com/DynamoDS/Dynamo/pull/15096)

### 3.3.0
#### User Enhancements
- Enable TuneUp profiler extension in Dynamo 3.X so that user can download and use updated TuneUp profiler from package manager in Dynamo 3.X.
>- TuneUp open in the right side panel no longer brings performance side effects to current Dynamo session
>- User can launch TuneUp anytime during the session to measure current workspace
>- User can sort data by clikcing on headers [PR](https://github.com/DynamoDS/TuneUp/pull/48)
>- User can access groups of nodes' execution time in list view so comparing group performance becomes possible [PR](https://github.com/DynamoDS/TuneUp/pull/51)
>- User can export performance data from TuneUp to check offline [PR](https://github.com/DynamoDS/TuneUp/pull/49)
>- User can access revise TuneUp controls layout for a cleaner profiler view


- Ensure package authors and consumers a joyful experience when creating, updating and downloading packages from Dynamo PackageManager in Dynamo.
>- Dynamo package author can publish package online right after it was published locally. [PR](https://github.com/DynamoDS/Dynamo/pull/15408)
>- Dynamo package author can access Deprecation option for undeprecated package only and not the other way around. [PR](https://github.com/DynamoDS/Dynamo/pull/15383)
>- Dynamo package author can now include package size automatically during publish and package consumer can access size info in package details. [PR](https://github.com/DynamoDS/Dynamo/pull/15411)
>- Dynamo package author, when publishing a new package, can add files and folder from different locations and rely on retain folder structure toggle to keep folder structure. [PR](https://github.com/DynamoDS/Dynamo/pull/15357)
>- Dynamo package consumer can search packages by package author. [PR](https://github.com/DynamoDS/Dynamo/pull/15338)
>- Dynamo package consumer can access clearer descriptions for the Autodesk own Dynamo packages


- CPython engine improvements and migration help
>- Create a PythonNet3 backed CPython package for Dynamo
>- Reimplement PyDict to Dictionary conversion
>- Reimplement GetManagedObject to return managed object wrapped by PyObject
>- Introduced menu item from Edit menu and workspace context menu to efficiently update Python engine versions for selected Python nodes at once. [PR](https://github.com/DynamoDS/Dynamo/pull/15475)

- Released the Engine package with the GraphEngine node, which runs a Dynamo graph file in a separate instance of Dynamo.

- Improved node help documentation
>- User can make nodes with special characters as part of name to display help content correctly now. [PR](https://github.com/DynamoDS/Dynamo/pull/15436)
>- User can access missing node help files from previous releases. [PR](https://github.com/DynamoDS/Dynamo/pull/15349) [PR](https://github.com/DynamoDS/Dynamo/pull/15447)
>- User can access updated DefineData node's sample file. [PR](https://github.com/DynamoDS/Dynamo/pull/15369) [PR](https://github.com/DynamoDS/Dynamo/pull/15407)

- Quality of life improvements
>- Dynamo user can access redesigned node icons with higher resolution for all OOTB nodes [PR](https://github.com/DynamoDS/Dynamo/pull/15283)
>- Dynamo user can accees redesigned state icons with high-resolution for warning/error/info bubble states. [PR](https://github.com/DynamoDS/Dynamo/pull/15454)
>- Dynamo user can get item from list with negative index. [PR](https://github.com/DynamoDS/Dynamo/pull/15205)
>- Dynamo user can access updated List.IndexOf node to return null as node value when index not found instead of -1 because of the change above. [PR](https://github.com/DynamoDS/Dynamo/pull/15440) Notice that: if any saved graph is relying on -1 index check as part of the graph, the graph author will need to update to use null check instead after Dynamo 3.3.0 release.
>- Dynamo user can access a better hierarchy of Graph Elements Scale settings in Preferences panel. [PR](https://github.com/DynamoDS/Dynamo/pull/15286)
>- Dynamo Player user can select a large number of Revit elements with the fact the list of element ids selected will more clearly match the element count. [PR](https://github.com/DynamoDS/Dynamo/pull/15366)
>- BIM manager can now configure video tutorials on Dynamo Home.[PR](https://github.com/DynamoDS/Dynamo/pull/15370)

#### Bug Fixes
>- Dyanamo is not loading after using a fake xml file to override settings. [PR](https://github.com/DynamoDS/Dynamo/pull/15279)
>- TuneUp shouldn’t change the graph view when opened. [PR](https://github.com/DynamoDS/TuneUp/pull/44)
>- TuneUp causes infinite loop situation / extreme lag when used in a large graph. [PR](https://github.com/DynamoDS/TuneUp/pull/44)
>- TuneUp will fail to register if not closed between graph runs. [PR](https://github.com/DynamoDS/TuneUp/pull/43)
>- Fixed a bug that extended characters did not display on English OS in Node Help from Documentation Browser. [PR](https://github.com/DynamoDS/Dynamo/pull/15377)
>- Fixed a bug where Curve.CoordinateSystemAtParameter and Curve.PlaneAtParameter no longer throw a warning when using parameter 1 for closed polycurves.
>- Fixed a bug where package install status do not reflect correctly in package search window. [PR](https://github.com/DynamoDS/Dynamo/pull/15373)
>- Used internal crash/error reporting system information to harden Dynamo, making connecting nodes more robust. [PR](https://github.com/DynamoDS/Dynamo/pull/15340)
>- Fixed a bug where placing node from library places multiple copies of it in a long lasting Dynamo session. [PR](https://github.com/DynamoDS/Dynamo/pull/15335)
>- Fixed a bug where DateTime.Components node shows unit of seconds(0-999) for millisecond port. [PR](https://github.com/DynamoDS/Dynamo/pull/15429)
>- Fixed a bug where default values for ports do not display in documentation browser when Dynamo is in a different locale other than English. [PR](https://github.com/DynamoDS/Dynamo/pull/15438)
>- Fixed a bug where search term for nodes with spaces in the name did not give expected results. [PR](https://github.com/DynamoDS/Dynamo/pull/15420)


#### Stability Fixes
>- Fixed a crash where Solid.Repair node fails in Civil3D context would cause a crash
>- Fixed a potential crash where an older version of DynamoCore not containing the PanelSurface type is run with Player pointing to a new version of DynamoCore that contains that type. [PR](https://github.com/DynamoDS/Dynamo/pull/15358)
>- Fixed a Revit crash when click on trust confirmation message that stays on screen after accessing Dynamo Preferences setting and closing Dynamo. [PR](https://github.com/DynamoDS/Dynamo/pull/15405)
>- Used internal crash/error reporting system information to harden Dynamo, making port height render more robust [PR](https://github.com/DynamoDS/Dynamo/pull/15319)
>- Used internal crash/error reporting system information to harden Dynamo [PR](https://github.com/DynamoDS/Dynamo/pull/15259)
>- Used internal crash/error reporting system information to harden Dynamo, making Connector Redraw more robust. [PR](https://github.com/DynamoDS/Dynamo/pull/15303)
>- Used internal crash/error reporting system information to harden Dynamo, making web component display more robust. [PR](https://github.com/DynamoDS/Dynamo/pull/15311)
>- Used internal crash/error reporting system information to harden Dynamo, making library view initialization more robust. [PR](https://github.com/DynamoDS/Dynamo/pull/15307)
>- Used internal crash/error reporting system information to harden Dynamo, making refesh in Workspace Reference view Extension more robust [PR](https://github.com/DynamoDS/Dynamo/pull/15432)
>- Used internal crash/error reporting system information to harden Dynamo, making package filtering by host more robust [PR](https://github.com/DynamoDS/Dynamo/pull/15430)
>- Used internal crash/error reporting system information to harden Dynamo, making tab folding in Python editor more robust [PR]()

#### Security Fixes 
>- Signatures for Dynamo binary Dynamo.Microsoft.Xaml.Behaviors.dll now signed correctly
>- Even though import statements in code block nodes are not executed they still import assemblies into the VM

#### Known Issues
>- When using TuneUp, Clicking on group does not focus on group yet on canvas. This will be available in the future
>- When using TuneUp v1.0.12 and below, if the export results file is open and user tries to export again, this would crash Dynamo
-> Connector pin is not placed in the first position yet from clean up node layout function
>- Removed one xml from Dynamo build to reduce build size. [PR](https://github.com/DynamoDS/Dynamo/pull/15295)

### 3.2.2
#### Bug Fixes
>- Fixed an issue where Dynamo would crash when copying a file into the OpenFile Dialog or the OpenTemplate Dialog. [PR](https://github.com/DynamoDS/Dynamo/pull/15361)
>- Fixed an issue where Dynamo info bubbles (as opposed to warnings or errors) do not show up on nodes after graph execution. [PR](https://github.com/DynamoDS/Dynamo/pull/15355)

### 3.2.1
#### User Enhancements
>- Updated Geometry nodes so they contain fully qualified namespaces for default args to avoid namespace conflicts. [PR](https://github.com/DynamoDS/Dynamo/pull/15337)
>- Home Open button now remembers last opened directory location. [PR](https://github.com/DynamoDS/Dynamo/pull/15323)
>- Added missing thumbnail to Dynamo sample files. [PR](https://github.com/DynamoDS/Dynamo/pull/15326)


#### Bug Fixes
>- Fixed an issue where Dynamo would crash when rendering the background preview with the instancing turned on. [PR](https://github.com/DynamoDS/Dynamo/pull/15313) 
>- Fixed an issue where code blocks did not render geometry correctly to the background preview with instancing turned on. [PR](https://github.com/DynamoDS/Dynamo/pull/15313)
>- Fixed duplicate package nodes in Library and Add-ons section.[PR](https://github.com/DynamoDS/Dynamo/pull/15315)
>- Updated pythonNet binaries which would fix the issue where dynamically emitted types don't emit correctly on net std. [PR](https://github.com/DynamoDS/Dynamo/pull/15306)


### 3.2.0

#### User Enhancements
>- Introduced a button in Python to convert tab indentations to space indentations, which allows users to run legacy code.  [PR](https://github.com/DynamoDS/Dynamo/pull/15179)
>- Introduced functionality to unpin and collapse all preview bubbles, including a menu item and a hotkey (CTRL + K) to trigger the command.  [PR](https://github.com/DynamoDS/Dynamo/pull/15117)
- Node improvements
>- Added two new PanelSurface nodes to the Dynamo geometry library: ByCustomOrthogonalLattice to create custom panel patterns, and SetTransform to apply translations, rotations, and scaling to panels.
>- Added new DefineData node that checks the type of incoming data. [PR](https://github.com/DynamoDS/Dynamo/pull/15154)
>- Improved the DefineData node through a class refactor, view customization, and tests refactor. [PR](https://github.com/DynamoDS/Dynamo/pull/15022)
>- Added a default name to an input node in custom node workspaces to prevent a warning state. [PR](https://github.com/DynamoDS/Dynamo/pull/15193)
- Look and feel
>- Added ability to hide or show axes in the background 3D preview under View > Background 3D Preview > Show/Hide Helpers. [PR](https://github.com/DynamoDS/Dynamo/pull/15137)
>- Updated the DefineData node user interface. [PR](https://github.com/DynamoDS/Dynamo/pull/15234)

- Home page improvements
>- Added default actions to the Open button (open file) and New button (new workspace) on the Dynamo homepage. [PR](https://github.com/DynamoDS/Dynamo/pull/15185)
>- Localized the Open and New buttons and the options under them on the homepage. [PR](https://github.com/DynamoDS/Dynamo/pull/15217)
>- Localized the new Dynamo Home. [PR](https://github.com/DynamoDS/Dynamo/pull/15187)
>- Added thumbnails for guided tours on the homepage. [PR](https://github.com/DynamoDS/Dynamo/pull/15141)
>- Enabled grid/list view selection on the homepage to persist across sessions. [PR](https://github.com/DynamoDS/Dynamo/pull/15215)
>- Added analytics coverage for the new Dynamo Home. [PR](https://github.com/DynamoDS/Dynamo/pull/15218)
>- Simplified the way homepage settings are serialized as part of Dynamo preferences. [PR](https://github.com/DynamoDS/Dynamo/pull/15223)
>- Ensured that updates to properties of recent graphs are reflected on the list of recent files on the homepage. [PR](https://github.com/DynamoDS/Dynamo/pull/15220)
>- Enabled localization of Dynamo Home on the web component level, which is independent of the Dynamo localization experience. [PR](https://github.com/DynamoDS/Dynamo/pull/15210)
>- Added localization on Dynamo Home (backup resources). [PR](https://github.com/DynamoDS/Dynamo/pull/15247)

- Performance
>- Improved performance in graphs that have errors, warnings, and info states, reducing the test case time from 1 minute to 3 seconds. [PR](https://github.com/DynamoDS/Dynamo/pull/15129)

#### Bug Fixes
>- Updated a warning about package version incompatibility. [PR](https://github.com/DynamoDS/Dynamo/pull/15150)
>- Modified the DefaultNodeAutocompleteCandidates functionality so it is executed only once. [PR](https://github.com/DynamoDS/Dynamo/pull/15158)
>- Fixed async tests by using setup/cleanup virtuals and enforcing the use of the proper SyncContext and Dispatcher. [PR](https://github.com/DynamoDS/Dynamo/pull/15159)
>- Ensured expected search results when typing fast in search. [PR](https://github.com/DynamoDS/Dynamo/pull/15183)
>- Fixed an issue that prevented the user from undoing group collapsing and renaming. [PR](https://github.com/DynamoDS/Dynamo/pull/15151)
>- Fixed a legacy issue where input and output symbol nodes were shown in the home workspace context, even though they are only useful in custom node workspaces. [PR](https://github.com/DynamoDS/Dynamo/pull/15204)
>- Fixed the way the Packages guide logs when the user completes it, ensuring more accurate usage data. [PR](https://github.com/DynamoDS/Dynamo/pull/15203)
>- Addressed an edge case where custom node placement would send a GUID instead of a node name for analytics, ensuring more accurate usage data. [PR](https://github.com/DynamoDS/Dynamo/pull/15213)
>- Fixed an issue where Dynamo would crash when placing List selector archi-lab Dynamo nodes on the canvas. Now, instead of Dynamo crashing, the node will fail to be placed. [PR](https://github.com/DynamoDS/Dynamo/pull/15224)
>- Fixed an issue with custom properties in the Graph Properties Extension where opening a custom node would clear custom properties present in the open graph file. [PR](https://github.com/DynamoDS/Dynamo/pull/15200)
>- Fixed an issue with custom properties in the Graph Properties Extension where automatic naming when adding a new property would produce identical property names in some situations. Now, custom properties will always produce a unique name when adding a new custom property. [PR](https://github.com/DynamoDS/Dynamo/pull/15200)
>- Fixed an issue where Dynamo would crash when selecting a node with a view extension. [PR](https://github.com/DynamoDS/Dynamo/pull/15231)
>- Fixed a bug that allowed incompatible lists. [PR](https://github.com/DynamoDS/Dynamo/pull/15235)
>- Improved the RemovePIIData API to accurately remove only sensitive personal information.  [PR](https://github.com/DynamoDS/Dynamo/pull/15236)
>- Fixed an issue where Dynamo would crash when the ViewModelBases was null. [PR](https://github.com/DynamoDS/Dynamo/pull/15239)
>- Added crash protection to the DynamoMessageBox display code during window owner assignment. [PR](https://github.com/DynamoDS/Dynamo/pull/15238)
>- Fixed an issue with extension assembly paths for Linux that was causing loading issues. [PR](https://github.com/DynamoDS/Dynamo/pull/15227)
>- Fixed a regression for the message box. [PR](https://github.com/DynamoDS/Dynamo/pull/15232)
>- Fixed an issue where the same graph opened twice would appear twice on the Dynamo homepage. [PR](https://github.com/DynamoDS/Dynamo/pull/15260)
>- Fixed an issue where Dynamo would crash when inserting a graph after changing language. [PR](https://github.com/DynamoDS/Dynamo/pull/15254)

#### Quality of Life improvements
>- Remove unnecessary dependencies in DynamoServices brought in by the MetadataLoadContext package [PR](https://github.com/DynamoDS/Dynamo/pull/15170)
>- Handle exceptions coming from 3d party packages [PR](https://github.com/DynamoDS/Dynamo/pull/15147)
>- Updating IssueTypePredicter workflow to use .NET 8 [PR](https://github.com/DynamoDS/Dynamo/pull/15199)
>- Alert user when publishing duplicated named files [PR](https://github.com/DynamoDS/Dynamo/pull/15225)
>- Define Data node revisions [PR](https://github.com/DynamoDS/Dynamo/pull/15229)
>- Add new boundary condition node [PR](https://github.com/DynamoDS/Dynamo/pull/15270)
>- Use new feature flag for ML data ingestion pipeline [PR](https://github.com/DynamoDS/Dynamo/pull/15262)

#### Removed Binaries
- System.Buffers.dll
- System.Collections.Immutable.dll
- System.Memory.dll
- System.Numerics.Vectors.dll
- System.Reflection.Metadata.dll
- System.Runtime.CompilerServices.Unsafe.dll

#### Known issues
- In DynamoSandbox or Dynamo for Revit, clicking the Open button in the HomeApp component (or any other functionality that opens a dialog from a React component) opens OpenFile dialog. Then, after some seconds, Dynamo freezes or crashes due to a internal WebView2 issue already reported in the WebView2Feedback repo.

### 3.1.0

#### User Enhancements
- Added the option to create a new workspace based on templates [PR](https://github.com/DynamoDS/Dynamo/pull/14871) [PR](https://github.com/DynamoDS/Dynamo/pull/14982)
> - Implemented Ctrl + T as a shortcut for creating a template-based workspace
> - Enabled opening a template to create a new home workspace that inherits all graph elements from the template, including graph properties  [PR](https://github.com/DynamoDS/Dynamo/pull/15073)

- Notification center experience 
> * Added a translated message when there are no notifications [PR](https://github.com/DynamoDS/Dynamo/pull/15002)
> - Revised the notification bell tooltip
> - Ensured that links in notifications always open in an external browser  [PR](https://github.com/DynamoDS/Dynamo/pull/14807)
> - Made the notifications panel dismissible by clicking outside the panel [PR](https://github.com/DynamoDS/Dynamo/pull/14734)
> - Improved the visual hierarchy for the Notifications Panel

- New ASM paneling interface in experiment mode
> - Added icons for paneling nodes
> - Added help docs, screenshots, and sample DYNs for paneling nodes
> - Improved boundary condition input for Paneling nodes
> - Added node and port XML documentation for all paneling nodes
> - Added node for conversion of panels to surface/polygons
> - Created a node to return all vertices for a given panel

- Performance improvements
> - Enhanced graph loading performance [PR](https://github.com/DynamoDS/Dynamo/pull/14929)
> - Enabled Geometry Instancing to be turned on/off in the Preferences panel [PR](https://github.com/DynamoDS/Dynamo/pull/14675)

- Look and feel
> - Increased the density of the library [PR](https://github.com/DynamoDS/Dynamo/pull/14881)
> - Updated node icons, which are clearer in higher resolutions [PR](https://github.com/DynamoDS/Dynamo/pull/14942)
> - Maintained library density with new high-resolution node icons [PR](https://github.com/DynamoDS/Dynamo/pull/15087)

- T-Spline nodes
> - Enabled use of T-Spline nodes out-of-the-box in Dynamo [PR](https://github.com/DynamoDS/Dynamo/pull/14923)
> - Temporarily removed T-Spline nodes from experimental mode in the Preferences panel
> - Added an icon for all T-Spline nodes
> - Made T-Spline nodes available in the search [PR](https://github.com/DynamoDS/Dynamo/pull/14965)
> - Made TSplines nodes available in Node Autocomplete results

- New Dynamo home experience, consistent with other Autodesk design tools (Dev Build only)
> - Released new Dynamo Home experience for locally built Dynamo, with more updates expected in the 3.2 release
> - Enabled drag and drop of .dyn files to open them in new Dynamo home [PR](https://github.com/DynamoDS/Dynamo/pull/15059)

- Quality of Life improvements
> - Included pins on wires when using the Tab key to select neighboring nodes [PR](https://github.com/DynamoDS/Dynamo/pull/15091)
> - Indicated that the Preferences panel is a blocking action [PR](https://github.com/DynamoDS/Dynamo/pull/14778)
> - Improved the run preview setting tooltip to better describe its functionality [PR](https://github.com/DynamoDS/Dynamo/pull/14842)
> - Allowed a node to remain selected when dragging it into a group [PR](https://github.com/DynamoDS/Dynamo/pull/14986)
> - Prevented conversion of dashes in the middle of sentences to bullets in notes [PR](https://github.com/DynamoDS/Dynamo/pull/14996)
> - Improved the Packages guided tour [PR](https://github.com/DynamoDS/Dynamo/pull/14870)
> - Corrected confirmation message wording when resetting package upload changes [PR](https://github.com/DynamoDS/Dynamo/pull/14850)
> - Saved "Don't show this screen again" setting upon closing the splash screen [PR](https://github.com/DynamoDS/Dynamo/pull/14866)
> - Provided a consistent experience when using the Dynamo number slider [PR](https://github.com/DynamoDS/Dynamo/pull/15093)
> - Added a warning message for 2.x packages loaded on Dynamo 3.0 [PR](https://github.com/DynamoDS/Dynamo/pull/15083)

#### Bug Fixes
- Fixed a bug where undoing renaming in a nested group caused visual artifact [PR](https://github.com/DynamoDS/Dynamo/pull/15067)
- Fixed a bug that caused a paste operation in the library to trigger a paste in the workspace [PR](https://github.com/DynamoDS/Dynamo/pull/14998)
- Fixed a bug to ensure the Node Autocomplete popup disappears after deleting a parent node [PR](https://github.com/DynamoDS/Dynamo/pull/14715)
- Fixed a bug that allowed a package author to publish a version of another user’s package [PR](https://github.com/DynamoDS/Dynamo/pull/15058)
- Fixed a bug where a large text string in Custom Selection nodes overlapped with controls on the left side [PR](https://github.com/DynamoDS/Dynamo/pull/14960)
- Fixed a bug where unhandled exceptions from extensions caused Dynamo to crash [PR](https://github.com/DynamoDS/Dynamo/pull/14840)
- Fixed a bug where node search wasn't working for parameter keyword-related cases in DynamoRevit [PR](https://github.com/DynamoDS/Dynamo/pull/14878) [PR](https://github.com/DynamoDS/Dynamo/pull/14917)
- Fixed a bug where Clockwork nodes weren't working with the IronPython2 package from the Dynamo team
- Fixed a bug where the package manager wasn't preserving sort order after a search [PR](https://github.com/DynamoDS/Dynamo/pull/15054)
- Fixed a bug where the "Python.Included.SciPy.dll" file was not versioned [PR](https://github.com/DynamoDS/Dynamo/pull/15055)
- Fixed a bug where the latest solar analysis package from the Dynamo team wasn't loading nodes
- Fixed a bug where unlocalized strings were displayed in the Issue Viewer dialog in Dynamo Player [PR](https://github.com/DynamoDS/Dynamo/pull/15041)
- Fixed a bug where Dynamo wouldn't start from Revit due to Python engine failing to load [PR](https://github.com/DynamoDS/DynamoRevit/pull/3040)
- Fixed a regression where typing an uppercase "V" in search pasted the clipboard [PR](https://github.com/DynamoDS/Dynamo/pull/14981)
- Fixed a bug where the close button on the Dynamo splash screen wasn't working [PR](https://github.com/DynamoDS/Dynamo/pull/15018)
- Fixed a bug where certain buttons and tooltips on the Dynamo splash screen weren't localized [PR](https://github.com/DynamoDS/Dynamo/pull/15065)
- Fixed a bug where an invalid timestamp was displayed for LaunchDarkly.Logging.dll in the DynamoForRevit add-in

#### New Binaries
- System.Buffers.dll
- System.Collections.Immutable.dll
- System.Memory.dll
- System.Numerics.Vectors.dll
- System.Reflection.Metadata.dll
- System.Runtime.CompilerServices.Unsafe.dll
- DSOffice.resources.dll

#### Known issues
- Localization of panel nodes help documentation will be available in the next Dynamo release (3.2.0).


### 2.19.5
#### Bug Fixes
* Fix incorrect confidence score display in ML suggestions. [PR](https://github.com/DynamoDS/Dynamo/pull/14829)
* Fix Export workspace as Image option from Menu Item. [PR](https://github.com/DynamoDS/Dynamo/pull/14809)
* Fix a bug that launching Dynamo Preferences panel would cause preview bubble to display incorrectly.[PR](https://github.com/DynamoDS/Dynamo/pull/14766)
* Re-enable copy/paste capabilities for library searchBar [PR](https://github.com/DynamoDS/Dynamo/pull/14492)
* Fix a bug certain binaries are not correctly signed [PR](https://github.com/DynamoDS/Dynamo/pull/15017)
* Fix a bug that closing splash screen with "Dont show this again" will not persist such setting [PR](https://github.com/DynamoDS/Dynamo/pull/15018)
* Fix graph update for primitive input nodes that are first initialized to null [PR](https://github.com/DynamoDS/Dynamo/pull/15020)
* Fix the bug that offset not working for a straight PolyCurve in Dynamo [PR](https://github.com/DynamoDS/Dynamo/pull/15029)
* Fix crash/freeze on systems with no AdskIdentityManager or any ADSK product [PR](https://github.com/DynamoDS/Dynamo/pull/15042)

#### User Enhancements:
* Add warning text to selection node's initial warning. [PR](https://github.com/DynamoDS/Dynamo/pull/14833)
* Multiline string to be better readable in Watch Node.[PR](https://github.com/DynamoDS/Dynamo/pull/14841)
* Refine the node autocomplete ML confidence settings.[PR](https://github.com/DynamoDS/Dynamo/pull/14497)
* Skip Lucene indexing process in UIless mode.[PR](https://github.com/DynamoDS/Dynamo/pull/14523)

### 3.0.4
#### Bug Fixes
* Show not authenticated message when user tries to use ML node autocomplete feature when not logged in. [PR](https://github.com/DynamoDS/Dynamo/pull/14959)
* Feature flags retrieval and client startup should be controlled by `NoNetworkMode` startup configuration option [PR](https://github.com/DynamoDS/Dynamo/pull/14976)
* Fix crash when ASM (adsk geometry lib) is not found in sandbox. [PR](https://github.com/DynamoDS/Dynamo/pull/14958)
#### User Enhancements:
* Add analytics for ML data pipeline. [PR](https://github.com/DynamoDS/Dynamo/pull/14936)

#### API Changes:
* ASM 229 is no longer supported, ASM 230 is the only version of the geometry library this release supports. [PR](https://github.com/DynamoDS/Dynamo/pull/14954)


### 3.0.3
#### Bug Fixes
* Apply the renaming tool to nodehelp docs so files with long names are hashed to shorter names with originial files deleted as duplicate. [PR](https://github.com/DynamoDS/Dynamo/pull/14844)
* Fix the bug that warning dialog should only show up once when the user has attempted to load an existing dll from another path. [PR](https://github.com/DynamoDS/Dynamo/pull/14890)
* Update Dynamo Samples [PR](https://github.com/DynamoDS/Dynamo/pull/14897) [PR](https://github.com/DynamoDS/Dynamo/pull/14914)
* Fix the bug that the 'AddPath' button came with the wrong style and behavior. Part of the Package Manager / Publish a Package /Markdown File Path. [PR](https://github.com/DynamoDS/Dynamo/pull/14889)
* Fix the bug that the retain folder structure toggle in Package Manager publish workflow does not work as expected [PR](https://github.com/DynamoDS/Dynamo/pull/14880)

#### New Binaries
* DynamoMLDataPipeline.dll

An extension for DynamoMLDataPipeline(DynamoMLDataPipeline_ExtensionDefinition.xml) has been added into the Dynamo extensions(bin/*/extensions) folder 

### 3.0.2
#### Bug Fixes
* Updates to Node AutoComplete ML TOU [PR](https://github.com/DynamoDS/Dynamo/pull/14825)
* Modified the PackageVersions list so it will return the packages versions descending. [PR](https://github.com/DynamoDS/Dynamo/pull/14828)
* PM: Removes retain folder structure option until it's fully baked. [PR](https://github.com/DynamoDS/Dynamo/pull/14813)
* Multiline string readability is now improved in Watch Nodes. [PR](https://github.com/DynamoDS/Dynamo/pull/14841)
* Add con(text) to selection node initial warning. [PR](https://github.com/DynamoDS/Dynamo/pull/14833)

### 3.0.1
#### User Enhancements:
* Updated sample files for Revit category. [PR](https://github.com/DynamoDS/Dynamo/pull/14775)

#### Bug Fixes
* Updated NodeAutoComplete ML data collection TOU blog hyperlink. [PR](https://github.com/DynamoDS/Dynamo/pull/14811)
* Package publish documentation is updated and restored access by clicking an info icon at Package Manager window. [PR](https://github.com/DynamoDS/Dynamo/pull/14808)
* Fixed the unresponsive Publish Current Workspace option, now a message box is displayed to the user if user tries to publish an unsaved custom node workspace. [PR](https://github.com/DynamoDS/Dynamo/pull/14808)
* Export workspace as Image option from Menu Item and ribbon restored. [PR](https://github.com/DynamoDS/Dynamo/pull/14809)
* Graphic Scale Units setting dropdown localization restored. [PR](https://github.com/DynamoDS/Dynamo/pull/14810)

### 3.0.0
Supports ASM229 and ASM230.

#### [API Changes](https://github.com/DynamoDS/Dynamo/wiki/API-Changes-in-Dynamo-3.0)

#### User Enhancements:
* Added new "NoNetwork" mode to command line arguments used in starting up Sandbox, DynamoCLI, and DynamoWPFCLI. [PR](https://github.com/DynamoDS/Dynamo/pull/14526). This mode runs Dynamo offline and disables the following features:
  * Sign-in and the ability to publish packages online
  * Notification center
  * ML node autocomplete requests are blocked
  * Disables usage agreement (consent dialog)
* Additionally, the `DisableAnalytics` flag can be used to disable analytics even when Dynamo is running online.
* Auto-migration of Formula node to Codeblock node during workspace deserialization. [PR](https://github.com/DynamoDS/Dynamo/pull/14196)
* Return more results for object based node autocomplete when using custom node output ports. [PR](https://github.com/DynamoDS/Dynamo/pull/14218)
* Display the proper language in the Splash Screen. [PR](https://github.com/DynamoDS/Dynamo/pull/14118)
* Updated Chart Nodes for Net6. [PR](https://github.com/DynamoDS/Dynamo/pull/14209)
* Add node info event and API under DynamoServices package for ProtoCore so libG could raise info message instead of warning message. Add mechanism for graph run to consume runtime infos and connect each of them with node. [PR](https://github.com/DynamoDS/Dynamo/pull/14234)
* Update sample graphs. [PR](https://github.com/DynamoDS/Dynamo/pull/14266)
* Progression work on the Package Manager - interactions between different parts of the package manager and between package manager and preferences screen  - added empty, loading, idle screens - work on the PacakgeDetailsExtension to allow hosting inside the PackageManager - misc refactor. [PR](https://github.com/DynamoDS/Dynamo/pull/14270) [PR](https://github.com/DynamoDS/Dynamo/pull/14278) [PR](https://github.com/DynamoDS/Dynamo/pull/14299)
* Switching from using the legacy search to the use of Lucene Search in the Dynamo Library. [PR](https://github.com/DynamoDS/Dynamo/pull/14287)
* Fixed remove item functionality by updating datacontext to the correct one containing the command. [PR](https://github.com/DynamoDS/Dynamo/pull/14334)
* PM: Versions now a drop-down allowing to install selected version instead of always installing the latest - install to selected folder option resurrection. [PR](https://github.com/DynamoDS/Dynamo/pull/14355)
* Clear any element binding data from DYN upon SaveAs. [PR](https://github.com/DynamoDS/Dynamo/pull/14394)
* PM: Pm search for packages – filters. [PR](https://github.com/DynamoDS/Dynamo/pull/14322)
* PM: removed the spacing between the filters bar and the datagrid. [PR](https://github.com/DynamoDS/Dynamo/pull/14406)
* Removing legacy search in Dynamo. [PR](https://github.com/DynamoDS/Dynamo/pull/14413)
* PM: when downloading package, use will get notified with a short status message in the bottom-hand side of the UI - this message existed before, it is now brought back in the UI. [PR](https://github.com/DynamoDS/Dynamo/pull/14474)
* Update of splash screen image. [PR](https://github.com/DynamoDS/Dynamo/pull/14478)
* Set Dynamo locale based on setting or host. [PR](https://github.com/DynamoDS/Dynamo/pull/14486)
* Search: Support added for Select All (Ctrl-A).  [PR](https://github.com/DynamoDS/Dynamo/pull/14516)
* PM: adding changes connected to the votes behavior - voting for packages functionality reinstated - checking for user votes on loading - if the user has already voted for a package prevents from voting again - ui updates. [PR](https://github.com/DynamoDS/Dynamo/pull/14390)
* Dynamo now has the Gate node in the Out of the Box Library.  The gate node allows you control the execution in sections of you graph.  An open Gate passes data through unchanged.  A closed Gate sends no data downstream. [PR](https://github.com/DynamoDS/Dynamo/pull/14528)
* For Dynamo Player, the legacy behavior for setting an output was a renamed Watch node.  This method was still supported when the IsOutput property was introduced.  Dynamo Player is now deprecating the renamed Watch node method and adding support via Dynamo config file.  This config option will be removed in a future release. [PR](https://github.com/DynamoDS/Dynamo/pull/14575)
* Data.ParseJson and Data.StringifyJson nodes have been improved to support serialization of most Dynamo standard data types.   This includes all Geometry types except Topology and Color, Location and Image.  Data.Remember node has been moved from the GenerativeDesign package to Dynamo core library.  The new node has improved accuracy in how it stores and restores data. [PR](https://github.com/DynamoDS/Dynamo/pull/14111)
* PM: Now displays empty screen message if the user has not logged in. [PR](https://github.com/DynamoDS/Dynamo/pull/14610)
* Implemeting Lucene Search Category Based. [PR](https://github.com/DynamoDS/Dynamo/pull/14663)
* PM: now able to publish new package version from my packages. [PR](https://github.com/DynamoDS/Dynamo/pull/14723)

#### Geometry Fixes:
* Fix for regression in PolyCurve.ByThickeningCurveNormal node.
* Fixed a bug that caused BoundingBox.ToCuboid to return null for a zero-height (2D) bounding box.
* The coordinate system of a bounding box created by. BoundingBox.ByMinimumVolume is now less likely to flip its axes when the input geometry varies. 

Bug Fixes:
* Assigning a specific weight for each field (previously only node Name had a different weight) and increasing weight for Category. [PR](https://github.com/DynamoDS/Dynamo/pull/14223)
* Fix groups loose associations with notes and nested groups when a custom node is created - Fix crash when undoing a group to group addition. [PR](https://github.com/DynamoDS/Dynamo/pull/14220)
* Failure expanding library sub categories. [PR](https://github.com/DynamoDS/Dynamo/pull/14242)
* Fixing missing nodes in Lucene nodes search. [PR](https://github.com/DynamoDS/Dynamo/pull/14258)
* Remove componentDidMount function from LibraryItem component that forced the scroll to bottom on library search results. [PR](https://github.com/DynamoDS/Dynamo/pull/14273)
* Fixing regressions related to Node Autocomplete. [PR](https://github.com/DynamoDS/Dynamo/pull/14275)
* Removes useless functions and commented legacy code - Updates according to ES6+ and javaScript recommended standards. [PR](https://github.com/DynamoDS/Dynamo/pull/14300)
* Fix an issue where deleting a watch3d node would break rendering of meshes in the main background preview. [PR](https://myshare.autodesk.com/personal/jorgen_dahl_autodesk_com/Documents/Fix%20an%20issue%20where%20deleting%20a%20watch3d%20node%20would%20break%20rendering%20of%20meshes%20in%20the%20main%20background%20preview)
* This PR renames the function that dispatch forward delete. event dispatchEvent to eventDispatcher avoiding side effects that prevent navigation to the clicked library category. [PR](https://github.com/DynamoDS/Dynamo/pull/14313)
* Fix for Packages tour (preventing crash). [PR](https://github.com/DynamoDS/Dynamo/pull/14338)
* Fix cast crash in HelixWatch3DViewModel. [PR](https://github.com/DynamoDS/Dynamo/pull/14351)
* Fixed the expected behavior for the search box to be disabled while the packages are being loaded. [PR](https://github.com/DynamoDS/Dynamo/pull/14352)
* Fix memory leaks from opening and closing Dynamo Splash Screen. [PR](https://github.com/DynamoDS/Dynamo/pull/14364) [PR](https://github.com/DynamoDS/Dynamo/pull/14366) [PR](https://github.com/DynamoDS/Dynamo/pull/14379)
* Fix bug with numeric display in preview bubbles. [PR](https://github.com/DynamoDS/Dynamo/pull/14377)
* Updated numeric input in PM: free input or use carets to increase/decrease number - used and restyled the IntegerUpDown control from DotNetProjects.Extended.Wpf.Toolkit, which is already part of DynamoCoreWpf. [PR](https://github.com/DynamoDS/Dynamo/pull/14374)
* Fixed an issue with double indexing of code block nodes within DynamoModel. [PR](https://github.com/DynamoDS/Dynamo/pull/14373)
* Quality of Life improvements to Graph Node Manager. [PR](https://github.com/DynamoDS/Dynamo/pull/14307)
* Improve searching speed in package manager. [PR](https://github.com/DynamoDS/Dynamo/pull/14381)
* Documentation: Changing the path of the PythonScript.txt so the warning message will be according to the user path. [PR](https://github.com/DynamoDS/Dynamo/pull/14419)
* Fix for element binding messagebox display on saveas. [PR](https://github.com/DynamoDS/Dynamo/pull/14424)
* Now only shows warning prompt if the node is a Python node. [PR](https://github.com/DynamoDS/Dynamo/pull/14438)
* Performance: Prioritize json loading over xaml loading. [PR](https://github.com/DynamoDS/Dynamo/pull/14477)
* Performance: Lucene search improvements. [PR](https://github.com/DynamoDS/Dynamo/pull/14428)
* Refine the node autocomplete ML confidence settings. [PR](https://github.com/DynamoDS/Dynamo/pull/14497)
* Nodes: changed order of zoom out states to favor package over preview off - priorities are Error > Warning > Info ; Frozen > Package > Preview > None. [PR](https://github.com/DynamoDS/Dynamo/pull/14507)
* Make sure the low confidence section only appears under ML recommendation mode. [PR](https://github.com/DynamoDS/Dynamo/pull/14518)
* Multiple Dynamo sessions can now use search independently. [PR](https://github.com/DynamoDS/Dynamo/pull/14513)
* Crash fix: Users with no votes are now able to start Dynamo. [PR](https://github.com/DynamoDS/Dynamo/pull/14535)
* PM: Previously the dependency property of the numeric control was an integer, which would work, but would be raising a conversion error in the background. [PR](https://github.com/DynamoDS/Dynamo/pull/14557)
* PM:  just shows the currently selected package download path. [PR](https://github.com/DynamoDS/Dynamo/pull/14559)
* PM: fixed a bug where my package would not initiate an install - attached RequestDownload handler. [PR](https://github.com/DynamoDS/Dynamo/pull/14571) [PR](https://github.com/DynamoDS/Dynamo/pull/14573)
* PM: height offset conversion - removed - AmbiguousMatchException - caused by the extended PackageManagerSearchElementViewModel hiding the Model property inside the base class. Renaming to SearchElementModel solved the issue - refactor - created PackageManagerSearchElementViewModel property getters to allow the View to bind to the ViewModel, and not directly to the Model. [PR](https://github.com/DynamoDS/Dynamo/pull/14555)
* Set a timeOut value of 100 in Dynamo Preference Settings and apply that configuration on notification service request. [PR](https://github.com/DynamoDS/Dynamo/pull/14564)
* PM: disables the search bar functionality while the results are being loaded - removed the double-binding through textchanged AND property binding - simplified code for timed trigger of search via the DispatcherTimer - added value difference check to stop reapplying the same one over and over - removed unnecessary un-subscriptions. [PR](https://github.com/DynamoDS/Dynamo/pull/14553)
* PM: now honors active filters while searching - refactor existing filter workflow. [PR](https://github.com/DynamoDS/Dynamo/pull/14591)
* Fix unintended serialization of the SelectedIndex for Input nodes. [PR](https://github.com/DynamoDS/Dynamo/pull/12087)
* PM:  removed the ability to update package version if not the creator of the package. [PR](https://github.com/DynamoDS/Dynamo/pull/14583)
* Dynamo no longer truncates the rare case of Node Warnings that are a combination of multiple runtime and build warnings. [PR](https://github.com/DynamoDS/Dynamo/pull/14514)
* Trace mechanism has dropped support for insecure SOAP deserialization, and now requires clients to use strings. Data is still intended to be opaque for users. [PR](https://github.com/DynamoDS/Dynamo/pull/14530)
* Replace Application.Current with HostAnalyticsInfo.HostName check. [PR](https://github.com/DynamoDS/Dynamo/pull/14574)
* Fix performance issue with feature flags, and deadlock with CLI wrapper. [PR](https://github.com/DynamoDS/Dynamo/pull/14637) [PR](https://github.com/DynamoDS/Dynamo/pull/14662)
* Add legacy trace warning when opening workspace. [PR](https://github.com/DynamoDS/Dynamo/pull/14628)
* Allow Watch3D nodes to run in software mode. [PR](https://github.com/DynamoDS/Dynamo/pull/14650)
* Add Guard for circular references that can impact Stringify.JSON and Remember node. [PR](https://github.com/DynamoDS/Dynamo/pull/14651)
* Improve Dynamo PreferenceSettings.Instance singleton behavior. [PR](https://github.com/DynamoDS/Dynamo/pull/14658)
* Fix a crash when using Dynamo for Revit dropdown nodes. [PR](https://github.com/DynamoDS/Dynamo/pull/14656)
* PM: The Publish package dialog now goes back to the first page when navigating away from the tab (on cancel only). [PR](https://github.com/DynamoDS/Dynamo/pull/14692) [PR](https://github.com/DynamoDS/Dynamo/pull/14696)
* Enhance dragging experience: created an invisible border to occupy the title bar to help with dragging experience. [PR](https://github.com/DynamoDS/Dynamo/pull/14699)
* PM: attempt to fix a crash when uploading a package and clearing the upload handle on success. [PR](https://github.com/DynamoDS/Dynamo/pull/14690)
* PM: dynamo would issue a warning and fail to publish a package if an unqualified file is being used, such as a dyf file already under package control - this check is done when publishing the package locally, but I have incorrectly added it to the process of creating a build preview, which stops the process for both local and online submit workflow. [PR](https://github.com/DynamoDS/Dynamo/pull/14711)
* PM: dynamo would issue a warning and fail to publish a package if an unqualified file is being used, such as a dyf file already under package control - this check is done when publishing the package locally, but I have incorrectly added it to the process of creating a build preview, which stops the process for both local and online submit workflow. [PR](https://github.com/DynamoDS/Dynamo/pull/14711)
* PM: now allows package version to start with 0 - cannot have 0.0.0 package version. [PR](https://github.com/DynamoDS/Dynamo/pull/14716)
* Graphic Element scale dropdown: Added a switch case that converts enum to their. respective resource strings for units. [PR](https://github.com/DynamoDS/Dynamo/pull/14744)
* Add dropdown selection handler after binding. [PR](https://github.com/DynamoDS/Dynamo/pull/14738)
* Fixing Regressions reported after changes related to Category Based Search. [PR](https://github.com/DynamoDS/Dynamo/pull/14740)
* Don't save file to recent files list if saveas is canceled. [PR](https://github.com/DynamoDS/Dynamo/pull/14735)
* Block recommended nodes when TOU is not accepted. [PR](https://github.com/DynamoDS/Dynamo/pull/14731)
* Fix a bug where installing the ironPython package from the workspace references extension can add 2 ironPython items to the engine dropdown on python node. [PR](https://github.com/DynamoDS/Dynamo/pull/14756)
* Cherrypick Heartbeat Log and NodeAutocomplete crash fix. [PR](https://github.com/DynamoDS/Dynamo/pull/14715)
* Fix crash when parent node is deleted while node autocomplete menu is displayed. [PR](https://github.com/DynamoDS/Dynamo/pull/14674)
* Zoom Extents for the background preview is now more accurate and predictable regardless of the size of the Dynamo application window. [PR](https://github.com/DynamoDS/Dynamo/pull/14674)

### 2.19.4
#### Bug Fixes
* The login button on splash screen reflects the current login state from in-process integrators
* Displays correct user name information for the packages that have missing user.

### 2.19.3
#### Bug Fixes
* Fix an issue where Dynamo launch could be significantly slower if lots of packages installed contain custom nodes

### 2.19.2
#### Bug Fixes
* Fix an issue where graphic helper scale preference (gizmos) would not work. [PR](https://github.com/DynamoDS/Dynamo/pull/14425)
* Fix an issue where preferences would not save and load correctly in host integrations. [PR](https://github.com/DynamoDS/Dynamo/pull/14427)
* Revert AvalonEdit to version 4.3 to align with Revit 2024 to avoid potential conflicts. [PR](https://github.com/DynamoDS/Dynamo/pull/14430)

### 2.19.1
#### User Enhancements: 
* Disable network traffic when using the DisableAnalytics flag. [PR](https://github.com/DynamoDS/Dynamo/pull/14393)

### 2.19

#### Bug fixes:
* Fixed the condition in which the Edit Port Properties will be visible for all Nodes. [PR](https://github.com/DynamoDS/Dynamo/pull/13915)
* Trust location warning mis-display after adjusting zoom scale. [PR](https://github.com/DynamoDS/Dynamo/pull/13921)
* Fix sort icon on package manager. [PR](https://github.com/DynamoDS/Dynamo/pull/13924)
* Fix Civil3D hostname to fix psuedo warning for package users. [PR](https://github.com/DynamoDS/Dynamo/pull/13910)
* Fixing the location of the engine label in the PythonScriptFromString node. [PR](https://github.com/DynamoDS/Dynamo/pull/13958)
* CLI fixes. [PR](https://github.com/DynamoDS/Dynamo/pull/13965)
* Splash screen fixes. [PR](https://github.com/DynamoDS/Dynamo/pull/13959) [PR](https://github.com/DynamoDS/Dynamo/pull/13989)
* Fixes a bug where enum backed dsobjects are not disposed fully. [PR](https://github.com/DynamoDS/Dynamo/pull/13975)
* Fixing height value for CustomColorPicker. [PR](https://github.com/DynamoDS/Dynamo/pull/13986)
* Fix python editor crash inside custom node. [PR](https://github.com/DynamoDS/Dynamo/pull/14020)
* Fixing bug that is hiding some ColorPicker controls when the machine scale > 100% [PR](https://github.com/DynamoDS/Dynamo/pull/14033)
* Fix for searching missing nodes in incanvas search. [PR](https://github.com/DynamoDS/Dynamo/pull/14030)
* Fix in Group Styles section for showing styles added correctly. [PR](https://github.com/DynamoDS/Dynamo/pull/14079)
* Node Autocomplete: Fix buttons placement in localized setting. [PR](https://github.com/DynamoDS/Dynamo/pull/14094)
* Preventing crash when inserting xml dyn graph files into workspace. [PR](https://github.com/DynamoDS/Dynamo/pull/14103)
* Fixing Lucene search result for overloaded nodes. [PR](https://github.com/DynamoDS/Dynamo/pull/14136)
* Fix the bug that deletion of search term in package search would make the results not respecting sort order. [PR](https://github.com/DynamoDS/Dynamo/pull/14180) 
* Fixing crash after opening and closing the PackageManager. [PR](https://github.com/DynamoDS/Dynamo/pull/14179)
* Fix groups loose associations with notes and nested groups when a custom node is created - Fix crash when undoing a group to group addition. [PR](https://github.com/DynamoDS/Dynamo/pull/14227)

#### User Enhancements: 
* Color picker improvements. [PR](https://github.com/DynamoDS/Dynamo/pull/13919)
* Replacing preview images and dyn files for PythonScript and PythonScriptFromString nodes. [PR](https://github.com/DynamoDS/Dynamo/pull/13923)
* Make single sign on usable from graphs. [PR](https://github.com/DynamoDS/Dynamo/pull/13917)
* Support enum default values in zero touch import. [PR](https://github.com/DynamoDS/Dynamo/pull/13925)
* Change the Watch3D node into a VariableInputNode. [PR](https://github.com/DynamoDS/Dynamo/pull/13896)
* Node UI improvements - hover state and pinning. [PR](https://github.com/DynamoDS/Dynamo/pull/13966)
* Python editor docking and undocking. [PR](https://github.com/DynamoDS/Dynamo/pull/13957) [PR](https://github.com/DynamoDS/Dynamo/pull/13984)
* Changed the shortcut combination for the Insert command - now uses Ctrl + Shift + I instead of Ctrl + I. [PR](https://github.com/DynamoDS/Dynamo/pull/13995)
* Aligned DesignScript class keyword color with Python. [PR](https://github.com/DynamoDS/Dynamo/pull/13998)
* Handle TabFolding edge-case inside Python editor. [PR](https://github.com/DynamoDS/Dynamo/pull/14004)
* Upgrade Greg Version to 2.5.0.5076 [PR](https://github.com/DynamoDS/Dynamo/pull/14025)
* Implementation of the Search functionality in the InCanvasSearch popup using [Lucene.NET](http://lucene.net/). [PR](https://github.com/DynamoDS/Dynamo/pull/14013) [PR](https://github.com/DynamoDS/Dynamo/pull/14028)
* Removed IronPython2 Warning Dialog message. [PR](https://github.com/DynamoDS/Dynamo/pull/14040)
* Improved chart node in-depth documentation by adding more detail, providing examples, and clarifying input data structures. [PR](https://github.com/DynamoDS/Dynamo/pull/14057)
* Implement a dynamic height resizing for notifications popup based on Notification Center height. [PR](https://github.com/DynamoDS/Dynamo/pull/14014)
* Minor changes in the Lucene Search functionality. [PR](https://github.com/DynamoDS/Dynamo/pull/14062)
* Added white border to preference view to increase visibility. [PR](https://github.com/DynamoDS/Dynamo/pull/14078)
* Dynamo user can now choose if they prefer the export file path include time stamp or not. [PR](https://github.com/DynamoDS/Dynamo/pull/14082)
* Lucene search in package manager. [PR](https://github.com/DynamoDS/Dynamo/pull/14098)
* Indexing installed package nodes using LuceneNET. [PR](https://github.com/DynamoDS/Dynamo/pull/14120)
* Created initial Package Manager View containing the separate functionalities (tabs) - reused existing controls, where possible, creating User Controls  - created new User Controls  - single View Model containing all separate View Models used for the individual controls - added unit and system tests for new functionalities (old view models were reused as is) - new style dictionary specific to the Package Manager added [PR](https://github.com/DynamoDS/Dynamo/pull/14075)
* Migration Assistant visual refresh. [PR](https://github.com/DynamoDS/Dynamo/pull/14145)
* Removed margin bottom offsets to the last 2 grid rows as to lessen the amount of offset the Toast row is pushed up from the bottom of the window. The figma mock-up shows a thick gray bottom line which partly hides the gap - that line is not to be implemented, though, and was present in the figma document by mistake (checked with the team). [PR](https://github.com/DynamoDS/Dynamo/pull/14173)
* A small fix around a limitation in how warnings were read - now captures the case where a warning does not have an href tag to it - will now display the full multiline text of a warning that does not have an href tag [PR](https://github.com/DynamoDS/Dynamo/pull/14174)
* Implementing the Lucene Search in Node Autocomplete Search functionality. [PR](https://github.com/DynamoDS/Dynamo/pull/14169)
* Implement UI changes that showcases to users what nodes come from a package. - Ensure Zoom State hierarchy is correct and test all cases where three states may be present. - Inject Package name into Description of each node. - Ensure Python Script node that has Engine text doesn’t overlap with new triangle corner package signifier. [PR](https://github.com/DynamoDS/Dynamo/pull/14178)
* Implements forward delete functionality for searchBar input in librariejs and the mechanism in dynamo to "binding" accelerator keys that are not supported in webview2. In other words we track accelerator keys in Dynamo and use javascript dispatchEvent method to trigger the librariejs event that execute the forward delete method. [PR](https://github.com/DynamoDS/Dynamo/pull/14217)
* Lucene: Assigning a specific weight for each field (previously only node Name had a different weight) and increasing weight for Category. [PR](https://github.com/DynamoDS/Dynamo/pull/14225)

#### API Changes:
* Make Linter Extension and API public. [PR](https://github.com/DynamoDS/Dynamo/pull/13902)

#### Geometry Fixes:
* Stability improvements to Curve.Extend methods for most Curve types. 
* Fix for regression in PolyCurve.ByThickeningCurveNormal node by aligning the default value of the normal with the positive Z-axis.
* Fixed a regression by allowing zero-height BoundingBox to create a zero-height Cuboid.

#### Known Issues:
* A `File -> SaveAs` command in Dynamo running in the context of a host can break element binding with the currently open host document. This is a change in behavior from Dynamo 2.17. To preserve element binding data, choose to only `Save` the DYN file to save changes.
* Opening and/or running a Dynamo graph in the context of a host application no longer marks the DYN dirty and therefore does not prompt a `Save` on closing it. This can lead to any element binding data generated on the previous execution being lost as it will not be saved to the DYN file. This in turn will lead to element binding being broken on a subsequent `Open` and `Run` of the same graph. To prevent this it is necessary to always save the workspace after a graph run even if it isn't marked dirty.

#### New Binaries
* CommandLine.dll 
* DotNetProjects.Wpf.Extended.Toolkit.dll 
* J2N.dll 
* Lucene.Net.Analysis.Common.dll 
* Lucene.Net.dll 
* Lucene.Net.Queries.dll 
* Lucene.Net.QueryParser.dll 
* Lucene.Net.Sandbox.dll 
* Microsoft.Extensions.Configuration.Abstractions.dll 
* Microsoft.Extensions.Primitives.dll
* MimeMapping.dll 
* Prism.dll 
* System.Diagnostics.DiagnosticSource.dll 
* System.Runtime.CompilerServices.Unsafe.dll 
* System.ValueTuple.dll 
* nodes\UnitsNodeModels.customization.dll 
* nodes\UnitsNodeModels.dll 
* nodes\en-US\UnitsNodeModels.resources.dll 


### 2.17.4
#### User Enhancements: 
* Disable network traffic when using the DisableAnalytics flag. [PR](https://github.com/DynamoDS/Dynamo/pull/14083)
* Fix analytics crash issue. [PR](https://github.com/DynamoDS/Dynamo/commit/31836715d66bbd55f4159fce3c4394639a0041d5)

### 2.16.2
#### Bug Fixes:
* Fix slider localization bug that would cause slider max to change [PR](https://github.com/DynamoDS/Dynamo/pull/14116)
* Fix the bug where File Trust warning horizontal center position could shift [PR](https://github.com/DynamoDS/Dynamo/pull/13312)
* Fix the bug in File Trust Message behavior [PR](https://github.com/DynamoDS/Dynamo/pull/13355)
* Improvement - Leave RenderPackage data intact when passed to AggregateRenderPackages [PR](https://github.com/DynamoDS/Dynamo/pull/13437)
* Fix the bug that the export image button shortcut does not do anything [PR](https://github.com/DynamoDS/Dynamo/pull/13550)
* Fix the crash by checking webview2 installed before launching DynamoSandbox [PR](https://github.com/DynamoDS/Dynamo/pull/13464)
* Fix the bug that custom node renamed itself after backup kicks in [PR](https://github.com/DynamoDS/Dynamo/pull/13854)  [PR](https://github.com/DynamoDS/Dynamo/pull/13585)

### 2.18.1
#### Bug Fixes:

* Fix a crash when using the code folding in the Python editor [PR](https://github.com/DynamoDS/Dynamo/pull/14005)
* Align DS class keyword color with python editor [PR](https://github.com/DynamoDS/Dynamo/pull/14002)
* Collision between isolate and insert shortcuts [PR](https://github.com/DynamoDS/Dynamo/pull/14002)
* Fix an issue with the `Surface.ToNurbsSurface` node [PR](https://github.com/DynamoDS/Dynamo/pull/14000)
* Fix a change in behavior to allow DynamoPlayer to pass extra arguments to DynamoCLI invocactions [PR](https://github.com/DynamoDS/Dynamo/pull/14000)
* Fix a change in behavior where file logging was disabled during CLI invocations in all contexts [PR](https://github.com/DynamoDS/Dynamo/pull/14000)



### 2.18

#### User Enhancements:

*   Live Charts display a clear description and detailed description [PR](https://github.com/DynamoDS/Dynamo/pull/13747)
*   Insert multiple instances of the same graph from extension with unique GUIDs [PR](https://github.com/DynamoDS/Dynamo/pull/13751)
*   Block Dynamo shortcuts when inside interactive guide mode [PR](https://github.com/DynamoDS/Dynamo/pull/13761) [PR](https://github.com/DynamoDS/Dynamo/pull/13808) [PR](https://github.com/DynamoDS/Dynamo/pull/13786)
*   Removed node font size setting from preferences [PR](https://github.com/DynamoDS/Dynamo/pull/13790)
*   Updated color picker UI to align with visual refresh [PR](https://github.com/DynamoDS/Dynamo/pull/13794) [PR](https://github.com/DynamoDS/Dynamo/pull/13824) [PR](https://github.com/DynamoDS/Dynamo/pull/13836)
*   Enable language selection in preferences panel [PR](https://github.com/DynamoDS/Dynamo/pull/13802) [PR](https://github.com/DynamoDS/Dynamo/pull/13819)
*   Enable python zoom scale in preferences panel [PR](https://github.com/DynamoDS/Dynamo/pull/13798)
*   Add an option to remember last opened Extensions in Dynamo that can be enabled/disabled from preference panel [PR](https://github.com/DynamoDS/Dynamo/pull/13812)
*   Add new Edit Python Port Properties option to rename and manage ports in `Python Script` node [PR](https://github.com/DynamoDS/Dynamo/pull/13788)
*   Update preferences layout alignment [PR](https://github.com/DynamoDS/Dynamo/pull/13825) [PR](https://github.com/DynamoDS/Dynamo/pull/13898)
*   Update Python node editor documentation [PR](https://github.com/DynamoDS/Dynamo/pull/13821)
*   Update Documentation Browser default start page content [PR](https://github.com/DynamoDS/Dynamo/pull/13848) [PR](https://github.com/DynamoDS/Dynamo/pull/13840)
*   Watch nodes will persist custom size across sessions [PR](https://github.com/DynamoDS/Dynamo/pull/13844)
*   Handle null values in watch node or preview bubbles [PR](https://github.com/DynamoDS/Dynamo/pull/13855)
*   Add tooltips for node categories in Library [PR](https://github.com/DynamoDS/Dynamo/pull/13857)
*   Add new backup settings in preference panel to manage backup interval and location [PR](https://github.com/DynamoDS/Dynamo/pull/13853)
*   Add new Live Chart nodes [PR](https://github.com/DynamoDS/Dynamo/pull/13631) [PR](https://github.com/DynamoDS/Dynamo/pull/13776)
*   Add documentation and tooltips related to Machine learning Node autocomplete feature [PR](https://github.com/DynamoDS/Dynamo/pull/13867)
*   Removed round edges from node icons and multiple UI fixes [PR](https://github.com/DynamoDS/Dynamo/pull/13880)
*   Update DynamoCore internals visibility for Dynamo Player rewrite [PR](https://github.com/DynamoDS/Dynamo/pull/13889)
*   Adjust color of highlighted items for better visibility in watch nodes and preview bubbles [PR](https://github.com/DynamoDS/Dynamo/pull/13905)
*   Add Pause Splash Screen and Run Preview option tooltip in preference panel [PR](https://github.com/DynamoDS/Dynamo/pull/13904)
*   Populate Color Picker with custom colors from group styles [PR](https://github.com/DynamoDS/Dynamo/pull/13903)
*   Updated Python Node help documentation [PR](https://github.com/DynamoDS/Dynamo/pull/13923)
*   Updated Node help images and dynamo example files (#13568) [PR](https://github.com/DynamoDS/Dynamo/pull/13574)
*   Set relevant library font size as per the height of the library [PR](https://github.com/DynamoDS/Dynamo/pull/13578)
*   Updated splash screen labels now localized [PR](https://github.com/DynamoDS/Dynamo/pull/13589)
*   Add cross-platform local build configuration for dotnet6.0 [PR](https://github.com/DynamoDS/Dynamo/pull/13547)
*   Add horizontal scroll bar in package details view [PR](https://github.com/DynamoDS/Dynamo/pull/13661)
*   Upgrade DynamoSample revit file to point to Revit 2024 [PR](https://github.com/DynamoDS/Dynamo/pull/13664)
*   Move Dynamo solution to VS2022 [PR](https://github.com/DynamoDS/Dynamo/pull/13668)
*   Identify the location of the tag inside markdown help files and correctly injects HTML code for that row [PR](https://github.com/DynamoDS/Dynamo/pull/13693)
*   Add new Working Range menu to workspaces that is isolated from the geometric scaling set in preferences [PR](https://github.com/DynamoDS/Dynamo/pull/13656)
*   More projects moved to cross-platform build [PR](https://github.com/DynamoDS/Dynamo/pull/13662)
*   Add new Insert graph feature to insert a graph definition into the workspace [PR](https://github.com/DynamoDS/Dynamo/pull/13705)
*   Avoid installing all the npm dependencies, instead use npm pack to fetch them [PR](https://github.com/DynamoDS/Dynamo/pull/13599)
*   Bring Dynamo window to the foreground after login [PR](https://github.com/DynamoDS/Dynamo/pull/13737)
*   Add new library zoom scaling option in preference panel to ajust and persist library zoom setting [PR](https://github.com/DynamoDS/Dynamo/pull/13733) [PR](https://github.com/DynamoDS/Dynamo/pull/13789)
*   Introduce Dynamo Service Mode as new CLI flag [PR](https://github.com/DynamoDS/Dynamo/pull/13659)
*   Dynamo now includes some popular Python Modules out of the box [PR](https://github.com/DynamoDS/Dynamo/pull/13728)
*   Python Node Editor Visual Update [PR](https://github.com/DynamoDS/Dynamo/pull/13732)
*   Python Node Editor Visual Update -- Align editor color scheme with the CBN design script [PR](https://github.com/DynamoDS/Dynamo/pull/13783)
*   Add support for Net6 target in DynamoCoreTests.dll [PR](https://github.com/DynamoDS/Dynamo/pull/13766)
*   Update LibG package reference to include linux binaries [PR](https://github.com/DynamoDS/Dynamo/pull/13804)
*   Hide missing ML autocomplete controls if option is set to hide it [PR](https://github.com/DynamoDS/Dynamo/pull/13934)
*   Update Live Chart Nodes Search Tags [PR](https://github.com/DynamoDS/Dynamo/pull/13843)
*   Restrict logging in service mode [PR](https://github.com/DynamoDS/Dynamo/pull/13860)
*   Add more logs for ASM load failures during tests [PR](https://github.com/DynamoDS/Dynamo/pull/13900)
*   Add better error messages for ZT import failure [PR](https://github.com/DynamoDS/Dynamo/pull/13911)
*   Make Linter Extension and API public [PR](https://github.com/DynamoDS/Dynamo/pull/13902)
*   Support embedded interop types when importing types from assemblies [PR](https://github.com/DynamoDS/Dynamo/pull/13813)

#### Bug Fixes:

*   Fix notification window now appears in the center of the screen [PR](https://github.com/DynamoDS/Dynamo/pull/13758)
*   Fix String from Object node to respect Number Format precision setting [PR](https://github.com/DynamoDS/Dynamo/pull/13744)
*   Fix a bug where Dynamo doesn't refresh the status of some packages after being loaded [PR](https://github.com/DynamoDS/Dynamo/pull/13770)
*   Fix a crash `List.AllIndicesOf` node that used to crash as soon as the checked list has any null entry [PR](https://github.com/DynamoDS/Dynamo/pull/13773)
*   Remove all usage of IsOptedIn for ADP and Added `USEEXCEPTIONTRACE` option for CER [PR](https://github.com/DynamoDS/Dynamo/pull/13822)
*   Fix a bug where ghost warnings were displayed in zoomed out graph even after resolving them [PR](https://github.com/DynamoDS/Dynamo/pull/13820)
*   Fix serializing dynamic python engines selection [PR](https://github.com/DynamoDS/Dynamo/pull/13841)
*   Fix a bug where Custom Nodes were renamed when auto-save functionality was triggered. [PR](https://github.com/DynamoDS/Dynamo/pull/13854)
*   Update mouse pointer when switching from geometry view back to graph view [PR](https://github.com/DynamoDS/Dynamo/pull/13881)
*   When duplicate node recommendations are returned from ML API relevant ports are connected [PR](https://github.com/DynamoDS/Dynamo/pull/13899)
*   Fix crash by adding null check for note view loaded. [PR](https://github.com/DynamoDS/Dynamo/pull/13908)
*   Fix trust warning location displayed incorrectly after adjusting zoom scale [PR](https://github.com/DynamoDS/Dynamo/pull/13921)
*   Fix Civil3D hostname to not display incorrect warning for package users [PR](https://github.com/DynamoDS/Dynamo/pull/13910)
*   Include all files from Markdown Directory to published package [PR](https://github.com/DynamoDS/Dynamo/pull/13607)
*   Fix docs browser and docs generator produce .md files with names that are too long. [PR](https://github.com/DynamoDS/Dynamo/pull/13588)
*   Fix Docs browser and docs generator md files with names that are too long. [PR](https://github.com/DynamoDS/Dynamo/pull/13588)
*   Adding localization for the sign in button states [PR](https://github.com/DynamoDS/Dynamo/pull/13612)
*   Fix bug where Data.OpenXMLImport node is sometimes bringing in Data, sometimes Formulas [PR](https://github.com/DynamoDS/Dynamo/pull/13647)
*   Update localized resource in Documentation Browser [PR](https://github.com/DynamoDS/Dynamo/pull/13672)
*   Fix scientific notation values that are read from Excel files [PR](https://github.com/DynamoDS/Dynamo/pull/13680)
*   Fix build by removing redundant entry for libg package in csproj [PR](https://github.com/DynamoDS/Dynamo/pull/13684)
*   Fix NodeView serialization to be consistent each time a graph is saved [PR](https://github.com/DynamoDS/Dynamo/pull/13663)
*   Fix contrast ratio between a group's background and group's text [PR](https://github.com/DynamoDS/Dynamo/pull/13682)
*   Fix input and output port menu when in zoomed out or zoomed in state [PR](https://github.com/DynamoDS/Dynamo/pull/13683)
*   Fix the memory issue that caused the serial tests to timeout [PR](https://github.com/DynamoDS/Dynamo/pull/13892)
*   Fix crash from using special characters in file paths by wrapping them in quotes [PR](https://github.com/DynamoDS/Dynamo/pull/13890)
*   Rename some long documentation files and add more logging to rename command. [PR](https://github.com/DynamoDS/Dynamo/pull/13894)
*   Fix sort icon on package manager. [PR](https://github.com/DynamoDS/Dynamo/pull/13924)

#### Geometry Improvements:

*   New ToNurbsSurface node with added option to unlimit the input surface before converting it to NURBS and Update Curve.ByBlendBetweenCurves node documentation [PR](https://github.com/DynamoDS/Dynamo/pull/13660)
*   Update geometry nodes icons [PR](https://github.com/DynamoDS/Dynamo/pull/13675)
*   Fix regression with Curve.SplitByPoints and Curve.SplitByParameter for PolyCurve [PR](https://github.com/DynamoDS/Dynamo/pull/13719)

#### Binary Delivery Changes:
2.18 introduces dependencies on 
* `Python.Included.SciPy`
[PR](https://github.com/DynamoDS/Dynamo/pull/13795)

#### Known Issues:
* Language selection will default to English in Dynamo due to technical limitations that require re-architecting part of Dynamo. This means a host application (i.e. Revit, Civil 3D) in a language (i.e. German, Polish) will open up in English until set back to a users chosen language. Once set, this will persist for all future sessions. 
* A `File -> SaveAs` command in Dynamo running in the context of a host can break element binding with the currently open host document. This is a change in behavior from Dynamo 2.17. To preserve element binding data, choose to only `Save` the DYN file to save changes.

### 2.17.3
#### User Enhancements: 
* Hide control to select node autocomplete option from Autocomplete search dialog when autocomplete options are turned off for users. [PR](https://github.com/DynamoDS/Dynamo/pull/13934)

### 2.17.2
#### User Enhancements: 
* new preference option for hiding autocomplete options from the UI. [PR](https://github.com/DynamoDS/Dynamo/pull/13834) [PR](https://github.com/DynamoDS/Dynamo/pull/13859)
### 2.17.1
#### User Enhancements:
* option to hide or show preview for nodes in group. [PR](https://github.com/DynamoDS/Dynamo/pull/13702)
* improve package manager search order. [PR](https://github.com/DynamoDS/Dynamo/pull/13700)
* unified UI info icons. [PR](https://github.com/DynamoDS/Dynamo/pull/13706)
* do not force users to sign in for non authenticated package routes. [PR](https://github.com/DynamoDS/Dynamo/pull/13725)
#### Bug Fixes:
* Fix a potential 30 second hang on Dynamo / DynamoPlayer startup. [PR](https://github.com/DynamoDS/Dynamo/pull/13685)
* defend against null references in workspace references. [PR](https://github.com/DynamoDS/Dynamo/pull/13696)

#### Geometry Improvements:
* Don't return a non zero exit code when shutting down the geometry library. [PR](https://github.com/DynamoDS/Dynamo/pull/13694)
* Fix regression with `Curve.SplitByPoints` and `Curve.SplitByParameter` for `PolyCurve`.[PR](https://github.com/DynamoDS/Dynamo/pull/13720)
#### Known Issues:
* Some nodes, like variable input nodes don't correctly display custom documentation in the docs browser.

### 2.17
#### User Enhancements:
* Improvements to Notification Center, [PR](https://github.com/DynamoDS/Dynamo/pull/13232)
* 'Mark all as read' functionality in Notification panel, [PR](https://github.com/DynamoDS/Dynamo/pull/13260)
* Disabled Network traffic When Notification Center is disabled, [PR](https://github.com/DynamoDS/Dynamo/pull/13286)
* Publish upload scan message box before publishing a package, [PR](https://github.com/DynamoDS/Dynamo/pull/13250)
* Updated versions for Greg(PackageManager client) and Analytics packages, [PR]( https://github.com/DynamoDS/Dynamo/pull/13294)
* Disabled package install and added visual indications for deprecated packages, [PR](https://github.com/DynamoDS/Dynamo/pull/13413)
* Import and Export Dynamo settings functionality in Preferences panel, [PR](https://github.com/DynamoDS/Dynamo/pull/13301)
* Updated the Node.js install instructions in the DynamoDS ReadMe.md, [PR](https://github.com/DynamoDS/Dynamo/pull/13352)
* Updated to WebView2 library, [PR](https://github.com/DynamoDS/Dynamo/pull/13330)
* Added more settings to Preferences panel, [PR](https://github.com/DynamoDS/Dynamo/pull/13358), [PR](https://github.com/DynamoDS/Dynamo/pull/13562)
* Default font size for Group styles, [PR](https://github.com/DynamoDS/Dynamo/pull/13447)
* Type identifiers in preview compact bubble, [PR](https://github.com/DynamoDS/Dynamo/pull/13394)
* Added new access keys for Dynamo toolbar items, [PR](https://github.com/DynamoDS/Dynamo/pull/13398)
* Update NewtonSoftJson to 13.0.1 to align with other ADSK product, [PR]( https://github.com/DynamoDS/Dynamo/pull/13399)
* Splash-screen in Dynamo Sandbox, [PR](https://github.com/DynamoDS/Dynamo/pull/13395)
* Localized Node Help Docs, [PR](https://github.com/DynamoDS/Dynamo/pull/13416)
* Zoom text in Python editor, [PR](https://github.com/DynamoDS/Dynamo/pull/13427)
* More options in wire context menu, [PR](https://github.com/DynamoDS/Dynamo/pull/13429)
* Updated descriptions for several nodes in the Core Node Models library to improve clarity and consistency: [PR](https://github.com/DynamoDS/Dynamo/pull/13424), [PR](https://github.com/DynamoDS/Dynamo/pull/13442)
* Remove Gallery feature, [PR](https://github.com/DynamoDS/Dynamo/pull/13438)
* Enabled Graph Preview States for new node, [PR](https://github.com/DynamoDS/Dynamo/pull/12908)
* ForgeUnits reference is updated to latest version, [PR](https://github.com/DynamoDS/Dynamo/pull/13444)
* Updated Documentation-browser view extension, [PR](https://github.com/DynamoDS/Dynamo/pull/13414), [PR](https://github.com/DynamoDS/Dynamo/pull/13568)
* Login Authentication in Dynamo, [PR](https://github.com/DynamoDS/Dynamo/pull/13445)
* Update Date Time node description on how to use it, [PR](https://github.com/DynamoDS/Dynamo/pull/13460)
* Dynamo Preference Settings include information about the user-folders in Dynamo Player and Generative Design, [PR](https://github.com/DynamoDS/Dynamo/pull/13441)
* Improvements to interactive guided tour, [PR](https://github.com/DynamoDS/Dynamo/pull/13510)
* Node Autocomplete improvements, [PR](https://github.com/DynamoDS/Dynamo/pull/13410)
* Machine Learning suggestions for Dynamo Node autocomplete, [PR](https://github.com/DynamoDS/Dynamo/pull/13496)
* Update ML NodeAutocomplete Documentation, [PR](https://github.com/DynamoDS/Dynamo/pull/13602)
* Improves API for localizing obsolete node messages, [PR](https://github.com/DynamoDS/Dynamo/pull/13580)
* LibG updates, [PR](https://github.com/DynamoDS/Dynamo/pull/13509), [PR](https://github.com/DynamoDS/Dynamo/pull/13598)

#### Bug Fixes:
* Fix DynamoRevit crash when WebView2 is initialized, [PR](https://github.com/DynamoDS/Dynamo/pull/13245)
* Fix for Dynamo generic crash, [PR](https://github.com/DynamoDS/Dynamo/pull/13269)
* Fix crash in Dynamo-Revit, when closing Dynamo with notifications panel opened, [PR](https://github.com/DynamoDS/Dynamo/pull/13299)
* Fix slider going out of control while sliding in localized environments, [PR](https://github.com/DynamoDS/Dynamo/pull/13348)
* Fix regression in Dynamo where after installing a package during a session the node preview bubble and background preview would not operate correctly, [PR](https://github.com/DynamoDS/Dynamo/pull/13363)
* Fix bug for the File Trust dialog, [PR](https://github.com/DynamoDS/Dynamo/pull/13355)
* Multiple globalization UI bug fixes, [PR](https://github.com/DynamoDS/Dynamo/pull/13419)
* Fix issue loading file if it contains null list of workspace references, [PR](https://github.com/DynamoDS/Dynamo/pull/13423)
* Fix dropdown input nodes when running from player with Dynamo open, [PR](https://github.com/DynamoDS/Dynamo/pull/13403)
* Bug fixes in LibG, [PR](https://github.com/DynamoDS/Dynamo/pull/13490)
* Fix crash when interacting with Dynamo notifications window, [PR](https://github.com/DynamoDS/Dynamo/pull/13520)
* Fix regressions in background preview render for some list of objects and update API behavior for AggregateRenderPackages: [PR](https://github.com/DynamoDS/Dynamo/pull/13437)
* Watch3d Updates fixes some regressions, [PR](https://github.com/DynamoDS/Dynamo/pull/12150)
* Fix CustomNode view layout after it is saved, [PR](https://github.com/DynamoDS/Dynamo/pull/13585)
* Fix misalignment of the sub-list dots, [PR](https://github.com/DynamoDS/Dynamo/pull/13608)
* Fix an issue where a notification is shown if a package has no node libraries in a protected location, [PR](https://github.com/DynamoDS/Dynamo/pull/13626)
* Fix Dynamo Popup Directions, [PR](https://github.com/DynamoDS/Dynamo/pull/13624)

#### Geometry Improvements:
* Attempted to improve rendering of curves that should be hidden by meshes when geometry is far from camera, [PR](https://github.com/DynamoDS/Dynamo/pull/13338)
* Support latest ADSK geometry kernel, update to ASM 229, [PR](https://github.com/DynamoDS/Dynamo/pull/13451)
* Add icons for new geometry nodes, [PR](https://github.com/DynamoDS/Dynamo/pull/13265), [PR](https://github.com/DynamoDS/Dynamo/pull/13528)

#### Known Issues:
- Dynamo can hang or crash on certain computers at startup time due to WPF render thread failures. Currently, these issues have been found to occur only on Windows machines with multiple GPUs and look to be related to WebView2. There are a couple of workarounds that one can try before you restart Dynamo:
    * Set the `UseHardwareAcceleration` property to `false` in the Dynamo preference settings `DynamoSettings.xml` file and restart Dynamo. 
    * With `UseHardwareAcceleration` set to `true`, force your Dynamo application (e.g. DynamoSandbox.exe or Revit.exe) to run with the high-performance GPU on your machine and try relaunching Dynamo.
    * Disable one of the GPUs and try relaunching Dynamo.
### 2.16.1
#### Bug Fixes:
* Fixed regression with selection nodes in Revit. [PR](https://github.com/DynamoDS/Dynamo/pull/13334)
* Fixed regression where after installing a package during a session the node preview bubble and background preview would not operate correctly.[PR](https://github.com/DynamoDS/Dynamo/pull/13363)
* Applied the same bug fix in 2.15.1

### 2.16.0

#### Notable Integration Changes:
* This version now requires ASM 228.5 minimum to function, support for ASM 227 -228.4 is dropped in order to better support polycurves.

#### User Enhancements:
* Enabled `ArbitraryDimensionArrayImport `attribute for function return values, [PR](https://github.com/DynamoDS/Dynamo/pull/13055)
* Updated the `File Path` node to open the last set file path in the file open dialog, [PR](https://github.com/DynamoDS/Dynamo/pull/13064), [PR](https://github.com/DynamoDS/Dynamo/pull/13083)
* VM performance optimization in determining types in arrays, [PR](https://github.com/DynamoDS/Dynamo/pull/13079)
* Performance optimizations in the calculation of workspace references, [PR](https://github.com/DynamoDS/Dynamo/pull/13078)
* Enabled watch node to have a minimum height when displaying a list, [PR](https://github.com/DynamoDS/Dynamo/pull/13089)
* Resized the Group Styles panel in the Preferences window, [PR](https://github.com/DynamoDS/Dynamo/pull/13099)
* Cache information about the user being the author of a package to avoid multiple API calls upon right-clicking on the package in package manager preferences UI, [PR](https://github.com/DynamoDS/Dynamo/pull/13111)
* Visual restyling of dialogs, [PR](https://github.com/DynamoDS/Dynamo/pull/13075)
  * crash window restyle
  * agreement to collect usability data restyle
  * about box restyle
  * node name edit restyle; added inline rename when close-up (zoomed-in)
  * (package manager) terms of use restyle
* New notifications UI, [PR](https://github.com/DynamoDS/Dynamo/pull/13096)
* Added right-click context menu to allow `Pin wire`, [PR](https://github.com/DynamoDS/Dynamo/pull/13102)
* Added a new set of context menu items to allow the user to `Show/Hide all Wires` (connectors) from a group of selected Nodes, [PR](https://github.com/DynamoDS/Dynamo/pull/13102)
* Updates to toast notification messages, [PR](https://github.com/DynamoDS/Dynamo/pull/13130)
* Set the `null `color in the Preview and Watch Nodes, [PR](https://github.com/DynamoDS/Dynamo/pull/13131)
* More visual restyling updates, [PR](https://github.com/DynamoDS/Dynamo/pull/13133)
  * high-density design applied to various dialog windows
  * various dialog windows can now allow resizing to accommodate for long text displays
  * placement of buttons on the default Dynamo Message Box changed
  * added TitleBarButton icons for dark and light theme
  * light/dark theme for textboxes
  * quality of life improvement - minimum grip height to scroll bars
* New keyboard shortcut, `Alt + left` click to Ungroup Target Group, [PR](https://github.com/DynamoDS/Dynamo/pull/13157)
* WebBrowser component used in `Guided Tours` replaced by WebView2, [PR](https://github.com/DynamoDS/Dynamo/pull/13142)
* Added ability to resize watch node when there is a lot of data as a single item in a collection, [PR](https://github.com/DynamoDS/Dynamo/pull/13169)
* Added capability to close an open guided tour when switching to a new workspace, [PR](https://github.com/DynamoDS/Dynamo/pull/13180)
* `Graph Node Manager` localization updates, [PR](https://github.com/DynamoDS/Dynamo/pull/13178)
* Added capability to allow users to turn off `Notification Center` from the Preferences Panel, new look and feel for notification bell, [PR](https://github.com/DynamoDS/Dynamo/pull/13190)
* Series of bug fixes or updates to the `Graph Node Manager` view extension, see [PR](https://github.com/DynamoDS/Dynamo/pull/13069)
* Replaced WebBrowser by WebView2 in `DocumentationBrowser` view extension, [PR](https://github.com/DynamoDS/Dynamo/pull/13212)
* Added a new node that allows the user to pre-define a dropdown menu with an arbitrary number of customizable menu items, [PR](https://github.com/DynamoDS/Dynamo/pull/11958)
* Added `Trust Warning` learning content to Dynamo documentation browser, [PR](https://github.com/DynamoDS/Dynamo/pull/13229)
* Added documentation around package scanning, [PR](https://github.com/DynamoDS/Dynamo/pull/13235)
* Added notifications for users with infected package uploads, [PR](https://github.com/DynamoDS/Dynamo/pull/13235)

#### Bug Fixes:
* `FileTrustUI `and `GuidedTours` popups continue to show when the Dynamo window is inactive (focus has shifted away from Dynamo) and active again, [PR](https://github.com/DynamoDS/Dynamo/pull/13002)
* Fixed a bug where wires disappeared when moving group, [PR](https://github.com/DynamoDS/Dynamo/pull/12997)
* Updated text on Copy node contents from "Copy" to "Copy Contents", [PR](https://github.com/DynamoDS/Dynamo/pull/13060)
* Fixed `Dictionary.Values` to make it return arbitrarily ranked values as expected, [PR](https://github.com/DynamoDS/Dynamo/pull/13055)
* Fixed icons for `List.Reverse` and `List.SetDifference`
* Fixed a bug where a collapsed group changed width when the user moved it horizontally, [PR](https://github.com/DynamoDS/Dynamo/pull/13073)
* Fixed inconsistencies in some UI text, [PR](https://github.com/DynamoDS/Dynamo/pull/13077)
* Fixed an issue where Notes in Groups display a skewed vertical margin causing the Note to overlap when in the top position or push the boundary unrealistically when in the bottom position inside the Group, [PR](https://github.com/DynamoDS/Dynamo/pull/13068)
* Fixed a crash when the interactive guide is launched with an unaddressed file trust popup, [PR](https://github.com/DynamoDS/Dynamo/pull/13097)
* Prevented Shift-Drag crash when a single group selected, [PR](https://github.com/DynamoDS/Dynamo/pull/13098)
* Trusted locations edit path now works as expected for subdirectories, [PR](https://github.com/DynamoDS/Dynamo/pull/13109)
* Fixed function indicator bar on an output port, [PR](https://github.com/DynamoDS/Dynamo/pull/13108)
* Pinned Note correctly aligns to the Node once a warning is dismissed, [PR](https://github.com/DynamoDS/Dynamo/pull/13128)
* Fixed some edge cases where the `Inports`/`Outports` are wrongly colored when run at manual mode, [PR](https://github.com/DynamoDS/Dynamo/pull/13122)
* Fixed an engine regression in 2.15 where modified input nodes that were assigned non-primitive values were not updating, [PR](https://github.com/DynamoDS/Dynamo/pull/13136)
* Fixed a typo in a code block error message, [PR](https://github.com/DynamoDS/Dynamo/pull/13140)
* Fixed a bug where after panning, sometimes zooming did not zoom into the mouse position, [PR](https://github.com/DynamoDS/Dynamo/pull/13095)
* Fixed node alignment issues when they are inside a Group, [PR](https://github.com/DynamoDS/Dynamo/pull/13174)
* Fixed a bug in `Show Run Preview` feature where connectors were not colored as "invalid" when connecting an existing node to a newly added node, [PR](https://github.com/DynamoDS/Dynamo/pull/13173)
* Added proper handling of trusted location message in a custom node workspace, [PR](https://github.com/DynamoDS/Dynamo/pull/13138), [PR](https://github.com/DynamoDS/Dynamo/pull/13197)
* Localized UI strings in `Color Palette` node, [PR](https://github.com/DynamoDS/Dynamo/pull/13203)
* Fixed a crash when the geometry library is not loaded and a direct manipulator is created by preventing loading the extension in this scenario, [PR](https://github.com/DynamoDS/Dynamo/pull/13219)
* Fixed a bug with the `Getting Started Guide`, [PR](https://github.com/DynamoDS/Dynamo/pull/13222)

#### Geometry Improvements:
* Added new `PolyCurve` improvements and nodes
  * `ByJoinedCurves `and `ByGroupedCurves `now support trimming of input curves that might otherwise overlap
  * New `Heal` node to heal a self-intersecting curve by returning a new one that isn't self-intersecting 
* Added new `Curve.NormalAtParameter` node with an option to choose a consistent side of the curve for normals to point at
* `Curve.Offset` has been replaced by `Curve.OffsetMany` which can return one more offset curves
* Fixed `Cone `and `Cylinder `orientation when constructed using a reference coordinate system
* Fixed context coordinate system for `Arc`, `Ellipse`, `Circle`, and `EllipseArc`
* Fixed context coordinate system for `BoundingBox`
* Added `Solid `and `Surface` `Repair `nodes to repair invalid geometry
* Added Minimum volume bounding boxes - `BoundingBox.ByMinimumVolume`, `Geometry.OrientedBoundingBox` nodes
* Loft operations now fail with a warning when one or more of the guide curves are invalid instead of producing wrong results silently
* Added new .SAT and .SAB Import nodes that allow better control of how sat units are interpreted

### 2.15.2
#### Bug Fixes:
* Fixed an crash and broken background preview when starting Dynamo with the DisableAnalytics flag set to TRUE
* Fixed an issue with preview bubble and tessellation for the background preview. After installing a package during a session both would stop working correctly

### 2.15.1
#### Bug Fixes:
* Fixed an issue that version numbers of some analytics dlls were not updated

### 2.15.0
#### User Enhancements:
* Improved default group styles experience 
  * Default group styles are now localized in the preferences and group context menus [PR](https://github.com/DynamoDS/Dynamo/pull/12760)
  * The context menus for `Group Styles`, `Colors`, and `Font Size` now have a fixed width 
  * Group style names can now be a single character
* A new Getting Started guided tour is available, showing users how to add and connect nodes and run the graph
* Improved security warning settings and messages for Dynamo(with UI) users
  * Security tab is now available in the Preferences panel [PR](https://github.com/DynamoDS/Dynamo/pull/12800)
  * Users can add or remove any file path as a trusted location. The trusted location is enabled recursively
  * Users can enable or disable the file trust warning, which is shown when a graph is opened from an untrusted location
    * Users can click `Yes` on the warning to grant one-time trust to the file
    * Users can click `No, close file` on the warning to close the file and leave it untrusted
    * Users can click `Settings` on the warning to manually add the file path as trusted location
    * Users can check `Trust this file's location in the future.` when clicking `Yes` to grant long-term trust to the file location and add it to the trusted locations list
    * When a new trusted location is added not through the preferences panel, the notification will pop up
    * No behavior change for Dynamo CLI users
* Added a workspace footer to display additional information about nodes in warning/error/info states [PR](https://github.com/DynamoDS/Dynamo/pull/12774)
  * Clicking through the warnings or errors in the footer will cycle through and focus on each node in the warning/error state
* New OOTB Graph Node Manager view extension is available, which allows users a quick one-stop-shop solution for graph management. In this vein, the Graph Node Manager reveals insights in a number of areas, including a list of all current nodes in the graph, with information displayed for each node. Users can also export the current state to a CSV or JSON file or zoom in to the selected node. They can also add filters or search for nodes.
  * Management of Type - Function, Input, or Output
  * Management of State - Frozen, Preview Off, or Info
  * Management of Issues - Warnings, Errors, and Missing Content
  * Management of Outputs - Null and Empty List result
* Two new types of run status messages are now available
  * `Run completed with dismissed warnings` when all nodes with warnings are dismissed [PR](https://github.com/DynamoDS/Dynamo/pull/12882)
  * `Run blocked` when opening a graph not stored under a trusted location [PR](https://github.com/DynamoDS/Dynamo/pull/12953)
* Node selection can now be undone
* Updated all Primer references in Dynamo to point to the [newer version of the Primer](https://primer2.dynamobim.org)
* Allowed Dynamo packages to partially load if some of the assemblies are good [PR](https://github.com/DynamoDS/Dynamo/pull/12763)
* Added an icon to the `String.GetNumber` node [PR](https://github.com/DynamoDS/Dynamo/pull/12780)
* Updated the Dynamo About box to include more information about licenses [PR](https://github.com/DynamoDS/Dynamo/pull/13021)
* Added a Keep alive option to the `WPFCLI` [PR](https://github.com/DynamoDS/Dynamo/pull/12156)
* Prevented users from entering certain special characters as part of the package name in the Publish Package feature [PR](https://github.com/DynamoDS/Dynamo/pull/12802)
* Performance improvements
  * Callsite class performance improvement [PR](https://github.com/DynamoDS/Dynamo/pull/11921)
  * Convert StrongConnectComponent to use List vs Dictionary input type [PR](https://github.com/DynamoDS/Dynamo/pull/10355)
  * Optimize live execution of modified graphs [PR](https://github.com/DynamoDS/Dynamo/pull/9485)
  * Improve performance when dragging/moving annotations [PR](https://github.com/DynamoDS/Dynamo/pull/12924)
  * JIL Execution Cleanup and Speed Optimizations [PR](https://github.com/DynamoDS/Dynamo/pull/12895)
* Added launch darkly support so that in the future, Dynamo features can be enabled after distribution [PR](https://github.com/DynamoDS/Dynamo/pull/12801)
* Reduced Watch node default size in certain cases [PR](https://github.com/DynamoDS/Dynamo/pull/12829) [PR](https://github.com/DynamoDS/Dynamo/pull/12855)
* Updated port color based on node function state [PR](https://github.com/DynamoDS/Dynamo/pull/12826)
* Dynamo now supports CER, but the feature will be hidden under a feature flag for now [PR](https://github.com/DynamoDS/Dynamo/pull/12831)
* Added internal API for Dynamo integrators to modify the library layout for their built-in packages [PR](https://github.com/DynamoDS/Dynamo/pull/12848)
* Updated the Python version used in Dynamo to `3.9.12` [PR](https://github.com/DynamoDS/Dynamo/pull/12815)
* Added an icon to each node alignment option [PR](https://github.com/DynamoDS/Dynamo/pull/12858)
* Added additional node help documentation to DynamoCore [PR](https://github.com/DynamoDS/Dynamo/pull/12861)
* Assigned `F1` as the hotkey to display node help documentation [PR](https://github.com/DynamoDS/Dynamo/pull/12894)
* New workspace will inherit the current workspace scale factor setting [PR](https://github.com/DynamoDS/Dynamo/pull/12876)
* Added package links to the Package details view [PR](https://github.com/DynamoDS/Dynamo/pull/12877)
* A notification is raised at startup if an installed package targets a different host [PR](https://github.com/DynamoDS/Dynamo/pull/12990)
* `List.RemoveIfNot` now supports C# type such as that returned from Object.Type [PR](https://github.com/DynamoDS/Dynamo/pull/12956)
* Data types are now colored differently (same as CBN) in a Watch node and preview bubble [PR](https://github.com/DynamoDS/Dynamo/pull/12950)
* Added consistent crash error reporting experience for Autodesk integrations of Dynamo

#### Bug Fixes:
* Localization bug fixes
* Fixed Node To Code for list indexing expressions [PR](https://github.com/DynamoDS/Dynamo/pull/12805)
* The Extensions menu now correctly shows whether the Documentation Browser is open or closed [PR](https://github.com/DynamoDS/Dynamo/pull/12820)
* Fixed a bug where the default color (black) was not being set when the color palette node was placed using Node Autocomplete [PR](https://github.com/DynamoDS/Dynamo/pull/12819)
* Fixed a bug where a node in info state did not have a blue bar [PR](https://github.com/DynamoDS/Dynamo/pull/12836)
* Fixed a bug where publishing a new version of a package with content deleted would crash Dynamo [PR](https://github.com/DynamoDS/Dynamo/pull/12859)
* Addressed guided tour issues with the Terms of Use window [https://github.com/DynamoDS/Dynamo/pull/12872]
* Simplified Dynamo Model initialization about HostName [PR](https://github.com/DynamoDS/Dynamo/pull/12869)
* Fixed a bug where the margin was too tight on the context menu [PR](https://github.com/DynamoDS/Dynamo/pull/12890)
* Fixed a package publishing regression so that Dynamo marks the node library correctly [PR](https://github.com/DynamoDS/Dynamo/pull/12887)
* Fix a package publishing regression where user was unable to remove an item after publishing it it the next version [PR](https://github.com/DynamoDS/Dynamo/pull/12941)
* Fixed a bug where the installation spinner for packages spins forever in localized Dynamo [PR](https://github.com/DynamoDS/Dynamo/pull/12931)
* Fixed a bug where the user could not undo pinning a note to node [PR](https://github.com/DynamoDS/Dynamo/pull/12925)
* Fixed a bug where opening a graph results in a silent crash  [PR](https://github.com/DynamoDS/Dynamo/pull/12975)
* Fixed ghost warnings appearing when opening graphs [https://github.com/DynamoDS/Dynamo/pull/13015]

#### Geometry Improvements:
* Improved render time and memory usage required for the 3D Preview when drawing many primitives [PR](https://github.com/DynamoDS/Dynamo/pull/11914)
* GraphicDataProvider optimization for repeated calls to get similar object types for tessellation [PR](https://github.com/DynamoDS/Dynamo/pull/11920)
* Fixed a bug with the `TsplinesSurface.ByExtrude()` node, where the profile spans and uniform inputs were not used [PR](https://git.autodesk.com/Dynamo/LibG/pull/1305)
* Fixed a bug where a point projected to a plane or surface resulted in two projection directions [PR](https://git.autodesk.com/Dynamo/LibG/pull/1299)
* Improved point/polysurface projection performance, taking our test graph from ~2m 45s down to ~33s (5x faster) [PR](https://git.autodesk.com/Dynamo/LibG/pull/1299)


### 2.14.0
#### User Enhancements:
* Added new `GetNumber` node [PR](https://github.com/DynamoDS/Dynamo/pull/12332)
* Added ability to load new python engines dynamically
* Added lacing/list@level support to variable-input logic nodes
* Added a new option "unpin from node" in the Note context menu
* The method `InUse` will only check if the package is used in the Dynamo model regardless of the package load status
* Improvements to the rendering of coincident line/point/mesh geometry 
* "Learn more" link added to warning message in the `Point.ByCoordinates(x,y)` node
* Thread-safe Point-Mouse Manipulator and some speed improvements
* Implemented saving and loading the group styles in preferences settings XML file
* Always display `Add-ons` section together with `+` button to import new files
* Added Undo action to unpin a note from a node
* Added Control + Click to nodes and notes to remove from the current group [PR](https://github.com/DynamoDS/Dynamo/pull/12571)
* Enabled Group Style settings in the Preferences dialog
* Enabled the Dynamo Core selection styling to expose it in selection nodes in hosts such as Dynamo Revit
* Enable Shift + Left click to select more groups
* Added analytics tracking for installing packages, sorting, and viewing package details
* Enable `Create Group` context menu option when the selection includes groups
* Improved clarity of "Add to group" context menu item, by calling out the group target with "Add to this group"
* Added Node help docs in Dynamo Repo. See [PR](https://github.com/DynamoDS/Dynamo/pull/12684) for details.
* Added the Group style submenu in the Group context menu for the user to be able to select different group styles
* Added commands and APIs to allow a workspace to be created from JSON content. See [PR](https://github.com/DynamoDS/Dynamo/pull/12671) for details.
* Added styling of several message boxes for UI consistency
* Added triggers for showing the highlight when the mouse is over one of the Group Styles in the context menu
* Made the Group Style name in TextBox a mandatory field in `Preferences->General->Group Styles` panel
* Added appropriate tooltips for Input and Output Nodes
* Added localization support for Group style buttons
* Add visual-cue glyphs when the graph is zoomed-in/out. See [PR](https://github.com/DynamoDS/Dynamo/pull/12664) for details.
* Increased max-width of the label that counts the number of steps of the guided tour
* Several changes for the AnnotationView context menu for showing group styles and colors. [PR](https://github.com/DynamoDS/Dynamo/pull/12728)
* Mark workspace as modified when performing add/remove operation on Groups
* Hover interactions in the `Manage Preferences` dialog made consistent
* Added new node Info state in addition to error and warning states. The new state can be seen in the Integer-slider node.
* Visual updates to Dummy/unresolved node. [PR](https://github.com/DynamoDS/Dynamo/pull/12743)
* Do not include elements in collapsed group to box selection. [PR](https://github.com/DynamoDS/Dynamo/pull/12751)
* Visual indications for nodes acting as `Function`s. See [PR](https://github.com/DynamoDS/Dynamo/pull/12758) for details.

#### Bug Fixes:
* Fixed performance issue with error/warning bars on nodes
* Fix for Dynamo UI blocking during concurrent save/run operations
* Fixed crash with direct manipulation of points
* Fixed a graphics/rendering crash
* Null values are now converted to Boolean: False, arrays of null can be converted to Arrays of Boolean: False
* Fix in Package Manager Search for the filter to get the result by doing an intersection instead of a union
* The title in the "install a package" popup in the package guide tour is now localized
* Dynamo Freeze context menu item should be enabled when multiple nodes are selected
* Crash fixes by making Dynamo warnings thread-safe
* Fixed location of popup dialogs to always show at the center of parent dialogs [PR](https://github.com/DynamoDS/Dynamo/pull/12540), [PR](https://github.com/DynamoDS/Dynamo/pull/12655)
* Fixed bugs with nested language blocks used in DesignScript code in code block nodes. See more details in [PR](https://github.com/DynamoDS/Dynamo/pull/12658)
* Fixed a deserialization issue such that Dynamo no longer produces files that cannot be read by dynamo versions < 2.12 (See [API changes document](https://github.com/DynamoDS/Dynamo/wiki/API-Changes-in-Dynamo-2.14.0) for new `NodeInputData.Type2` property)
* `List.Contains` now gives consistent results with `Equals` node for number equality.
* Fixed annotation deselect behavior for a group with nested group
* Fixed error/warning count increasing on node upon doing unrelated graph actions
* Fixed an issue where the save method on the CustomNodeWorkspaceModel model was never called
* Fixed an issue to format package labels properly when version strings are long in `Preferences->Package Manager->Installed Packages`
* Fixed multiple issues with errors and warnings on nodes: 
- Compile-time and runtime warnings are now displayed on code block nodes correctly as multiple unique warnings
- Copy-pasting a CBN with warnings correctly shows warnings on the new node
- Obsolete node warnings are displayed as expected
- Node to code warnings on the resulting code-block node
- Dummy/unresolved node warnings are treated as persistent warnings so that they don't disappear on graph execution
* Display appropriate error message when a corrupt file is opened
* Fixed an issue to hide the delete button for default group styles
* Fixed node help markdown files search issue for nodes with overloads so nodes like `Point.ByCoordinates(x, y, z)` can query help docs correctly
* Fixed crash in "Node to code" by preventing it if any of the selected nodes are in an error state
* Fixed issue with Dynamo console log not updating for geometry scale preferences setting 
* Fix a bug with node autocomplete window 
* Fix for `Undo` stacks for adding multiple groups into a single group
* Fixed an issue with dismissing in-canvas search box
* Fixed an issue where unsaved changes were being discarded when the save dialog was dismissed

#### Geometry Improvements:
* New optional parameter `CutEndOff` for `SurfaceBySweep`, `SurfaceBySweep`, and `SolidBySweep`
* Projecting a curve onto a plane will treat the plane as an infinite geometry
* `Edge.CurveGeometry` now returns exact curve types

### 2.13.1
#### User Enhancements:

* Upgrade DynamoSample RVT to target Revit 2023 release. [PR](https://github.com/DynamoDS/Dynamo/pull/12507)
* Lock icon dimensions in library. [PR](https://github.com/DynamoDS/Dynamo/pull/12554)
* Disabling the package text search, filtering and sorting results options in the package guided tour. [PR](https://github.com/DynamoDS/Dynamo/pull/12517)
* Hide All context menu in workspace when displaying node context menu. [PR](https://github.com/DynamoDS/Dynamo/pull/12565)
* Update the foreground color of selection element description for Selection Node. [PR](https://github.com/DynamoDS/Dynamo/pull/12572)

#### Bug Fixes:
* Fix a crash bug when removing node from group that contains note. [PR](https://github.com/DynamoDS/Dynamo/pull/12551)
* Fix popup alignment when windows setting is set as right-handed. [PR](https://github.com/DynamoDS/Dynamo/pull/12491)
* Remove part of the shadow that is part of the popup pointer in guided tours as it is giving the impression that is not part of the popup. [PR](https://github.com/DynamoDS/Dynamo/pull/12503)
* Fix to visual bug when plugging a wire from an output port into an input port of a collapsed group. [PR](https://github.com/DynamoDS/Dynamo/pull/12537)
* Fix the cleanup node layout feature to not impact the contents of groups unless explicitly used on them. [PR](https://github.com/DynamoDS/Dynamo/pull/12535)
* Fix the issue where the description and tooltip information of DynamoUnits ZT nodes were missing in Dynamo 2.13. [PR](https://github.com/DynamoDS/Dynamo/pull/12566)
* Fix UI hang issue during concurrent save/run operations. [PR](https://github.com/DynamoDS/Dynamo/pull/12564)
* Adjustments to improve legibility of code block port representation in a collapsed group. [PR](https://github.com/DynamoDS/Dynamo/pull/12574)


### 2.13

#### User Enhancements:
* Dynamo Visual Refresh
    * Updated look and feel to the adopt the Autodesk Human Interface Guidelines and dark grey theme
    * Node Redesign
        * Nodes, Groups, Wires, Ports, Context Menus, Tooltips, etc updated to Autodesk HIG with dark grey theme
        * Ability to pin/unpin wires
        * Ability to break existing wire and add watch node in between with auto connection
        * Ability to drag node into group
        * Ability to collapse groups
        * Ability to select up/down stream node
        * Updated context menus on all visual elements
        * More visible error and warning states
    * Package Manager Redesign
        * New Package Search & Publish UI
        * Updated to Autodesk HIG with dark grey theme

* Dynamo Tours
    * Tours implemented with the Autodesk HIG with dark grey theme
    * Dynamo First Time Experience
    * Packages Guided Tour

* Expanded Workspace References Panel
    * Added Local Definitions
    * Added External Files

* Package Manager Preferences 
    * Added package states
        * Unload/Load Built-In packages
        * Added filtering of packages based on the state
    * Resolving package conflicts
        * Alert the user if there are conflicts loading packages from different locations
        * Config file option to disable the built in library loading location
        * Toggles for disabling loading packages from built-in package path and custom package paths
        * Packages work after downloading, regardless of the order of the dependencies being downloaded, without a restart, if possible
        * Option to install a package even though its dependencies are the wrong version
    * Schedule to unload packages in directories that are removed from the package search path

* Units
    * New Dynamo Unit nodes based on the Forge Unit SDK - [PR](https://github.com/DynamoDS/Dynamo/pull/12126)
    * Increased the precision of the Unit Conversion Node - [PR](https://github.com/DynamoDS/Dynamo/pull/12287)

* Analytics
    * All analytics network traffic eliminated when ADP disable flag is set
    * Additional crash data
    * Node group actions
    * Pin/Unpin note actions
    * Node context menu actions
    * Wire management actions
    * Package Manager actions
    * Workspace dependencies
    * Updated analytics to use ADP 4

* Python
    * Python3 Autocomplete
    * Removed IronPython from Dynamo Core and provided it as a package in Package Manager

* Performance improvements
    * Eliminated NodeSearch redundant iterations [PR](https://github.com/DynamoDS/Dynamo/pull/12056)
    * Removed memory bottlenecks in workflows
        * Port context - [PR](https://github.com/DynamoDS/Dynamo/pull/12062)
        * Node context - [PR](https://github.com/DynamoDS/Dynamo/pull/12074)
        * Wire context - [PR](https://github.com/DynamoDS/Dynamo/pull/12091)
    * Improve speed of DesignScript VM FullGC - [PR](https://github.com/DynamoDS/Dynamo/pull/11923)

* Load custom UI node views from separate WPF-based assemblies in packages

* Security Updates
    * Resolved issues identified by security scans in 3rd party dependencies
    * Validated current level of package certificate verification
    * Validated the current limits on package loading paths 
    * Adopted OAuth2 in Package Manager for those host applications that provide an OAuth token

* Removed CEFSharp and replaced with MSWebBrowser - [PR](https://github.com/DynamoDS/Dynamo/pull/11957)

* Added a menu item to hide/show Preview Bubbles

* Graphics Improvements
    * LibG Tessellation Improvement

* Group discrete curve paths into one or more PolyCurves

* Updated the Agreement to Collect Usability Data Dialog to use the new Autodesk logo - [PR](https://github.com/DynamoDS/Dynamo/pull/12181)


#### API Changes:
* DynamoCoreWPF
    * Many WPF controls which are no longer used are removed. 

* LibG
    * New methods 
        * PolyCurve.ByGroupedCurves
        * PolyCurve.ByThickeningCurveNormal
    * Deprecated Method
        * PolyCurve.ByThickeningCurve

* ProtoCore
    * New methods
        * Utils.StringUtils.BreakTextIntoLInes
        * Utils.StringUtils.IsStringSpacesWithTabs
        * Utils.StringUtils.SpaceToTabConversion
        * Utils.StringUtils.TabToSpaceConversion
        * ProtoFFI.CLRModuleType.FFIMethodAttributes

* DynamoCore
    * New constructors 
        * Dynamo.Graph.Annotations.AnnotationModel.AnnotationModel
        * Dynamo.Graph.Notes.NoteModel.NoteModel
    * New methods 
        * Dynamo.Graph.Annotations.AnnotationModel.ContainsModel
        * Dynamo.Graph.Nodes.NodeModel.SelectDownstreamNeighbours
        * Dynamo.Graph.Nodes.NodeModel.SelectUpstreamNeighbours
        * Dynamo.Graph.Nodes.NodeModel.SelectUpstreamAndDownstreamNeighbours

* DynamoUtilities
    * New methods 
        * DynamoUtilities.PathHelper.FileInfoAtPath
        * DynamoUtilities.PathHelper.GetFileSize

* New Python Engine APIs
    * New APIs have been added to the "Dynamo.PythonServices" namespace, located in the DynamoServices assembly

* Some of the highlights:
    * IronPython2 evaluator is no longer delivered as part of Dynamo. It is however available as a package on https://www.dynamopackages.com
    * Available python engines will be queryable through Dynamo.PythonServices.PythonEngineManager.Instance.AvailableEngines collection
    * API users can interact with each available python engine through the Dynamo.PythonServices.PythonEngine class.


#### Bug Fixes:

* Fixed Vertices are cloned every time a new input is connected to the ByCombinedTSplineSurfaces node
* Fixed T-Spline surface from Alias can't be combined with a TS surface from Dynamo
* Fixed Package Manager ordering based on downloads is reversed - [PR](https://github.com/DynamoDS/Dynamo/pull/12245)
* Fixed Installing a package with dependencies tries to uninstall packages unnecessarily - [PR](https://github.com/DynamoDS/Dynamo/pull/12308)
* Fixed Installed packages view is cut off and some packages cannot be viewed
* Fixed NodeAutocomplete on node with multiple output port creates wire from the first port
* Fixed entering a wrong path in CBN and zoom to object causes a crash
* Fixed tooltip on the Python editor’s Save button
* Fixed Node warnings must not be cleared when a Point.ByCoordinates or Curve.PointAtParameter node is unselected
* Fixed IsVisibleInDynamoLibrary attribute not working for ZT public classes
* Fixed Dynamo menu access keys don't work properly - [PR](https://github.com/DynamoDS/Dynamo/pull/12340)
* Fixed Certain user action should set workspace hasunsavedchanges = true - [PR](https://github.com/DynamoDS/Dynamo/pull/12015) [PR](https://github.com/DynamoDS/Dynamo/pull/12066)
* Fixed Installed Packages Expander is not listing installed packages
* Fixed CRASH: Delete node with right-click at the same time - [PR](https://github.com/DynamoDS/Dynamo/pull/11927)
* Defended against CRASH: NullReferenceException when drawing background preview - [PR](https://github.com/DynamoDS/Dynamo/pull/12054)
* Defended against CRASH: PathTooLongException in DynamoViewModel.ShowSaveDialogAndSaveResult
* Defended against CRASH: NullReferenceException when mouse is released on the dynamoworkspace view - [PR](https://github.com/DynamoDS/Dynamo/pull/11930)
* Defended against CRASH: InOutPortPanel on NodeView calls measure on its children - [PR](https://github.com/DynamoDS/Dynamo/pull/11935)
* Defended against CRASH: NullReferenceException when drawing background preview - [PR](https://github.com/DynamoDS/Dynamo/pull/12054)
* Defended against crashes loading blocked assemblies
* Defended against some XamlParseExceptions
* Fixed Similar DS code blocks give inconsistent results
* Fixed When a path is removed and later restored, the package nodes are duplicated
* Fixed VM dispatching call to wrong method at runtime
* Fixed Crash in helix when unplugging laptop from external monitor while leaving Dynamo open
* Fixed Built-In Packages can be uninstalled
* Fixed Missing localization for Built-In Packages
* Fixed Buttons looks strange when not hovered
* Fixed Package deprecation options are visible to non-owners
* Fixed Package nodes are duplicated when packages are reloaded on closing and reopening the preferences dialog
* Fixed TuneUp (When downloaded) still show's up under View - [PR](https://github.com/DynamoDS/TuneUp/pull/39)
* Fixed Crash when altering function in code block
* Fixed ASM complains converting TSM files to B-Rep if created with a T-Splines version greater than the version currently loaded - [PR](https://git.autodesk.com/Dynamo/LibG/pull/1263)
* Fixed Creating a circular dependency, then correcting it or Undoing, puts all downstream nodes into a bad state
* Fixed Design Script function cannot be found when opening a graph

#### Known Issues:

* Collapsed Groups - These will be resolved in a future release and don't impact graph execution behavior.
    * Code Block nodes with wires coming out of Collapsed Groups (Either parent or child) are visually broken. 
    * Collapsed Groups can enter a visually strange state when using `Cleanup Node Layout (Ctrl + L)` where wires and ports do not line up until you select the group. 

* In DynamoSandbox, node state bars appear and disappear slowly.

* In the Packages Interactive Guide, you must have the Library open for the tour to behave correctly as the tour will not open the Library automatically for you yet. 

* Files containing selection or dropdown nodes, which are marked `IsInput` will fail to open in Dynamo versions previous to 2.12. This will be fixed in a newer version of Dynamo, for other workarounds see this [forum post](https://forum.dynamobim.com/t/faq-my-dyn-dyf-file-from-2-12-2-13-wont-open-in-older-versions-of-dynamo/74049)

### 2.12.1
* Hotfix release to address a security issue for D4R.
* Updated Greg.dll (Package Manager Client) and RestSharp references - verified that downloads from DPM are using TLS 1.2 in Sandbox. [PR](https://github.com/DynamoDS/Dynamo/pull/12165)
* Removed Greg and RestSharp references from LibraryViewExtension and ViewExtensionLibraryTests.

### 2.12
#### Bug Fixes:
* Fix a bug that Node AutoComplete Results for certain Node Model nodes are incorrect. [PR](https://github.com/DynamoDS/Dynamo/pull/11631)
* Fix a bug that turning on _Show Edges setting_ causes blank Geometry View. [PR](https://github.com/DynamoDS/Dynamo/pull/11597)
* Fix a bug that in some edge cases deleting a node with no connection or deleting a node which is the right end edge of the graph will not mark the graph as modified. [PR](https://github.com/DynamoDS/Dynamo/pull/11601)
* Fix a crash that would happen when Node Autocomplete triggered on the output port of watch node.[PR](https://github.com/DynamoDS/Dynamo/pull/11668)
* Fix a bug that on certain user machines, string values can not be displayed correctly. [PR](https://github.com/DynamoDS/Dynamo/pull/11682)
* Fix a crash when the entire line of python code is removed during migration. [PR](https://github.com/DynamoDS/Dynamo/pull/11794)

#### User Enhancements:
* Node Autocomplete
   * Improve Node Autocomplete UI to match the Dynamo Visual Refresh styling. [PR](https://github.com/DynamoDS/Dynamo/pull/11663)
   * Enable Node Autocompletion for output ports of Dynamo nodes. [PR](https://github.com/DynamoDS/Dynamo/pull/11638)
   * Enable Node AutoComplete for custom nodes. [PR](https://github.com/DynamoDS/Dynamo/pull/11653)
   * Add dedicated Node AutoComplete section in Dynamo Getting Started tour [PR](https://github.com/DynamoDS/Dynamo/pull/11593)
   * Added dedicated Node Autocomplete documentation which can display in the right-side panel. [PR](https://github.com/DynamoDS/Dynamo/pull/11690)
   * Improve the placement experience of a new node from Node AutoComplete feature user picked. [PR](https://github.com/DynamoDS/Dynamo/pull/11775) [PR](https://github.com/DynamoDS/Dynamo/pull/11782)
   * Improve node-autocomplete search so that instead of using only the node name to match the search key, include node's keywords and description as well.[PR](https://github.com/DynamoDS/Dynamo/pull/11613)
   * Node Autocomplete can now be triggered using double left-click instead of Alt + left Click. [PR](https://github.com/DynamoDS/Dynamo/pull/11710)
* Reorganized Dynamo menu UI [PR](https://github.com/DynamoDS/Dynamo/pull/11526) [PR](https://github.com/DynamoDS/Dynamo/pull/11534) [PR](https://github.com/DynamoDS/Dynamo/pull/11541) and more
   * Remove icons that were inconsistent and only display for certain menu items
   * Create dedicated **Extensions** top-level menu item for extensions related user actions
   * Create dedicated **Dynamo** top level menu item to host **About**, **Agreement to Collect Usability Data**, **Preferences**, **Exit Dynamo**
   * Remove **Settings** menu item and create a dedicated Preferences Panel to host Dynamo settings
* Add a dedicated Preferences Panel to host Dynamo settings
   * When changes inside the dialog saved, display the last saved time [PR](https://github.com/DynamoDS/Dynamo/pull/11671)
   * Controls are grouped by different categories in sub-panels and a lot of them are put under expanders
   * Analytics support for user actions [PR](https://github.com/DynamoDS/Dynamo/pull/11696)
* Packages management
   * Add a dedicated Package Manager subpanel in Preferences panel to host all package management-related settings. [PR](https://github.com/DynamoDS/Dynamo/pull/11734)
   * Add documentation related to publishing a package to Package manager inside dynamo. [PR](https://github.com/DynamoDS/Dynamo/pull/11539)
   * Move package search paths to preferences settings [PR](https://github.com/DynamoDS/Dynamo/pull/11762)
   * Move Installed Packages list control to the new Preferences Panel.[PR](https://github.com/DynamoDS/Dynamo/pull/11750)
   * Add a dropdown to list all package paths where packages can be downloaded. [PR](https://github.com/DynamoDS/Dynamo/pull/11747)
   * Add Dynamo Built-In Packages path as part of the default search paths under **Node and Package Path** expander.[PR](https://github.com/DynamoDS/Dynamo/pull/11622)
   * Dynamo now informs users conflict loading packages from different locations while built-in packages path will come with the highest priority. [PR](https://github.com/DynamoDS/Dynamo/pull/11554)
   * Add Package states under Debug mode for Dynamo developers. [PR](https://github.com/DynamoDS/Dynamo/pull/11698)
   * Legacy installed packages view removed. [PR](https://github.com/DynamoDS/Dynamo/pull/11791)
* Add Graph properties view extension which user can set the following properties to help annotate the graph [PR](https://github.com/DynamoDS/Dynamo/pull/11675)
   * Description
   * Author
   * GraphDocumentationURL
   * Thumbnail
   * CustomProperties which can be saved in graph _ExtensionWorkspaceData_
* New OpenXML nodes
   * Add OpenXML nodes to import/export data from/to excel spreadsheet. While using these two nodes, installation of MS office is no longer a requirement before running the graph. [PR](https://github.com/DynamoDS/Dynamo/pull/11599)
   * Return bool instead of void for node OpenXMLExportExcel to indicate if the node has successfully written data into spreadsheet. [PR](https://github.com/DynamoDS/Dynamo/pull/11666)
   * Add new samples for OpenXML export/import excel nodes. [PR](https://github.com/DynamoDS/Dynamo/pull/11672)
* Add new **If** node that would simply return the true value or false value based on the test condition with list level and lacing support. [PR](https://github.com/DynamoDS/Dynamo/pull/11481) [PR](https://github.com/DynamoDS/Dynamo/pull/11728)
* CopyFile node now returns true if the copy action succeeded for the user, return null with a warning if the action failed, plus do DestinationPath validation.[PR](https://github.com/DynamoDS/Dynamo/pull/11798)
* Linter
   * Add new Linting view extension which works with Graph status tab in the right-side panel to reveal home workspace issues. [PR](https://github.com/DynamoDS/Dynamo/pull/11634) [PR](https://github.com/DynamoDS/Dynamo/pull/11759)
   * Add new dialog when a user saves the graph while there are unresolved linting issues in the graph. The Dialog gives two options either continue to save the graph with the issues or cancel the save and show the Graph Status extension. [PR](https://github.com/DynamoDS/Dynamo/pull/11757)
   * Add a new Graph Type section in the GraphMetadataViewExtension that displays and links the active linter if there are any selected.[PR](https://github.com/DynamoDS/Dynamo/pull/11777)
   * Add a persistent notification when issues are present in the graph. [PR](https://github.com/DynamoDS/Dynamo/pull/11776)
* Add expander in the Workspace References panel to fold all package references.[PR](https://github.com/DynamoDS/Dynamo/pull/11744)

* Python
    * Add migration support to migrate clr.AddReferenceToFileAndPath() to clr.AddReference() in python migration tool. [PR](https://github.com/DynamoDS/Dynamo/pull/11708)
    * Add a Reset button in Preferences Panel to reload CPython modules and mark graph HasUnSavedChanges to help dynamo users who write their own python modules in CPython deal with the difference in module import/reload between CPython and IronPython. [PR](https://github.com/DynamoDS/Dynamo/pull/11714)
    * Add Python dependency info to packages and display it in PackageManager UI. [PR](https://github.com/DynamoDS/Dynamo/pull/11731)
* Updated node description for **List.IndexOf** node to reduce confusion on usage. [PR](https://github.com/DynamoDS/Dynamo/pull/11735)
* Enable NTML authenticator to support users behind proxy env to use Dynamo package manager. [PR](https://github.com/DynamoDS/Dynamo/pull/11385)
* Analytics updates. [PR](https://github.com/DynamoDS/Dynamo/pull/11805) [PR](https://github.com/DynamoDS/Dynamo/pull/11857)


#### API Changes:
* Dynamo workspace now adds a few new properties to support better DYN documentation [PR](https://github.com/DynamoDS/Dynamo/pull/11444) 
    * New **Thumbnail** property to the workspace model, which stores a Base64 encoded string to represent the thumbnail
    * New **Author** property to the workspace model, which stores a normal string to represent the author of the graph
    * New **GraphDocumentationURL** property to the workspace model, which stores a URL string to represent a link to the documentation page for this workspace
```
  "Thumbnail": "",
  "GraphDocumentationURL": null,
  "Author": "None provided"
```
* Add documentation for exceptions thrown by UpdateModelValue API. [PR](https://github.com/DynamoDS/Dynamo/pull/11630)
* Add Linting APIs which includes a Linter manager that handles subscription to the active linter and manages all the linter issues in the graph. [PR](https://github.com/DynamoDS/Dynamo/pull/11673)
* Improve existing **ReadyParams** API so that we can have better control over graph opening and closing operations as part of an extension. [PR](https://github.com/DynamoDS/Dynamo/pull/11726)
* Deleted ChangeScaleFactorCommand property on DynamoViewModel.

#### Geometry Fixes:
* Improve geometry nodes performance and memory optimization for the render pipeline. [PR](https://github.com/DynamoDS/Dynamo/pull/11395) [PR](https://github.com/DynamoDS/Dynamo/pull/11658) [PR](https://github.com/DynamoDS/Dynamo/pull/11752)
* Treat Plane as infinite geometry for intersections and Point projections
* Fixed a bug with Sweep operation using PolyCurve as sweep path. See [forum issue](https://forum.dynamobim.com/t/curve-offset-direction-is-inconsistent/11385).
* Geometry node documentation improvements

#### Geometry Behaviour Changes:
1. Co-incident curve-plane intersection:   
Before: Just the coincident curve is returned   
After: Both coincident curves and points of intersection are returned

2. Order of intersection results returned with Plane-PolyCurve intersections is different

#### Known Issues:
* Node help control removed in this release since node help docs will now be displayed in Documentation Browser. [PR](https://github.com/DynamoDS/Dynamo/pull/11660)
* New binaries:
   * DocumentFormat.OpenXml.dll for the new excel node on OpenXML standards
   * GraphMetadataViewExtension.dll for graph properties feature set
   * LintingViewExtension.dll for the linter feature set
* Invoking node autocomplete on a port that is not a valid designscript identifier may trigger a crash.
* The `Show Preview Bubble` setting is missing from the _Preferences Panel_ and will be added in the next release.
* When new custom node workspace created, an extra property of `Author` is added into dyf while it currently does nothing
* Files containing selection or dropdown nodes, which are marked `IsInput` will fail to open in Dynamo versions previous to 2.12. This will be fixed in a newer version of Dynamo, for other workarounds see this [forum post](https://forum.dynamobim.com/t/faq-my-dyn-dyf-file-from-2-12-2-13-wont-open-in-older-versions-of-dynamo/74049)

### 2.11.2 Alias HotFix
Bug Fixes:
* Address an issue were some network traffic is still present even with ADP disable flag active. 



### 2.11.1
Bug Fixes:
* Address known issue where geometry operations might lose trimming edges. 
    * As a consequence of this fix - the following improvement has been reverted and delayed:
        
    * `NurbsSurface operations should return exact types in more cases.`



### 2.11.0
User Enhancements:
* Add ExportExcel node with `write as string` option. [PR](https://github.com/DynamoDS/Dynamo/pull/11291)
* Improve migration.xml lookup for entries without exact signatures. [PR](https://github.com/DynamoDS/Dynamo/pull/11379)
* Third-party licenses updated. [PR](https://github.com/DynamoDS/Dynamo/pull/11408)
* Lots of improved node descriptions, names, and tooltips.
* Watch Node is now resizable!
* Multi node graph modifications should be much faster! [PR](https://github.com/DynamoDS/Dynamo/pull/11230)
* Improved UI for publishing packages when marking node libraries. [PR](https://github.com/DynamoDS/Dynamo/pull/11462)
* Python2/IronPython2 engine warnings will be now be displayed if graphs use IronPython2 or packages which use IronPython2!!
* Crash reports should include loaded packages when posting to github. [PR](https://github.com/DynamoDS/Dynamo/pull/11500)
* Improved performance of undo/redo. [PR](https://github.com/DynamoDS/Dynamo/pull/11519)
* Improve layout of new nodes placed by node autocomplete. [PR](https://github.com/DynamoDS/Dynamo/pull/11414)
* Documentation available inside package publish view regarding marking binaries as node binaries. [PR](https://github.com/DynamoDS/Dynamo/pull/11539)

API Changes:
* Add basic standard library support (loading location) for internal use only. [PR](https://github.com/DynamoDS/Dynamo/pull/11383)
* Dock and Undocking of view extensions should use static ID and will raise warning otherwise. [PR](https://github.com/DynamoDS/Dynamo/pull/11394)
* Extensions now support api for saving and loading data! [PR](https://github.com/DynamoDS/Dynamo/pull/11347)
* Add new configuration option to StartupConfiguration to disable analytics for the entire process. [PR](https://github.com/DynamoDS/Dynamo/pull/11513)


Bug Fixes:
* Improve sanitization of markdown docs.
* Fix a regression in node2code when converting binary operators. [PR](https://github.com/DynamoDS/Dynamo/pull/11373)
* Fix a bug with Python3 engine hanging at startup time in multithreaded environments. [PR](https://github.com/DynamoDS/Dynamo/pull/11508)
* Fixed a bug in Python3 engine where properties on base classes could hide derived class methods.
* Fix a bug where node autocomplete functionality might close by itself. [PR](https://github.com/DynamoDS/Dynamo/pull/11487)
* Fix a bug with sandbox geometry library lookup. [PR](https://github.com/DynamoDS/Dynamo/pull/11479)
* Fix a bug in Alias where the gallery might be shown on every startup. [PR](https://github.com/DynamoDS/Dynamo/pull/11530)
* Fix a bug where Dynamo crashes after being idle for many hours. [PR](https://github.com/DynamoDS/Dynamo/pull/11537)
* Improve issue where Dynamo failed to load latest port names and tooltips by using node model attributes. [PR](https://github.com/DynamoDS/Dynamo/pull/11553)

Geometry Fixes:
* Significantly reduced memory use/leak when lofting solids.
* Significantly reduced memory use/leak in polycurve workfflows.
* Significantly reduced memory leaks when nodes return an exception/warning when failing to create geometry.
* Fixed bugs when using transformed points as input to point projection and prune methods.
* Pt/Pt distance calculations are twice as fast in most cases.
* Updated docs for `ProjectInputOnto` nodes.
* NurbsSurface operations should return exact types in more cases.
* Fix crash when passing empty list to point.prune duplicates.
* Fix issue were scaling a trimmed surface non uniformly would untrim the surface during conversion to nurbssurface.
* Fix a crash when using non utf-8 characters in paths to geometry library during Dynamo startup.

#### Known Issues:
* When one or more `NurbsSurface`s are used in a Boolean operation such as Surface.Difference, Geometry.Trim, etc. the resulting surface may have trimming curves. If this surface with the trimming curves is used in a downstream operation (such as Geometry.Explode) it could result back in a NurbsSurface without the trimming curves and therefore lose its trimmed edges. This is a regression in 2.11 and will be fixed in a subsequent update.
* Files from Dynamo 2.12 or newer containing selection or dropdown nodes, which are marked `IsInput` fail to open. This will be fixed in a newer version of Dynamo, for other workarounds see this [forum post](https://forum.dynamobim.com/t/faq-my-dyn-dyf-file-from-2-12-2-13-wont-open-in-older-versions-of-dynamo/74049)

### 2.10.1
User Enhancements:
* Updated to include Revit 2022 sample rvt [PR](https://github.com/DynamoDS/Dynamo/pull/11381)
* Added package loading analytics support [PR](https://github.com/DynamoDS/Dynamo/pull/11366)
* No longer aggregate node execution in analytics [PR](https://github.com/DynamoDS/Dynamo/pull/11356)
* Revised icons for AnyTrue and AnyFalse nodes [PR](https://github.com/DynamoDS/Dynamo/pull/11361)


Bug Fixes:
* Fixed a bug where no adsk signature applied to Analytics.Net.ADP.dll [PR](https://github.com/DynamoDS/Dynamo/pull/11434)
* Fixed a bug where Dynamo hangs the first time evaluating a CPython node in Revit/Civil3D by switching to use sync version of CPython setup/installation method [PR](https://github.com/DynamoDS/Dynamo/pull/11428)
* Fixed a bug where the output when a dictionary is provided to nodes like `String from Array` and `String from Object` was not meaningful [PR](https://github.com/DynamoDS/Dynamo/pull/11358)
* Fixed a bug where an exception thrown in console about int64 slider was not accurate [PR](https://github.com/DynamoDS/Dynamo/pull/11360)
* Fixed a bug where Dynamo crashes when any view extension returning random GUIDs is getting undocked [PR](https://github.com/DynamoDS/Dynamo/pull/11394)
* In the CPython3 engine, `IDisposable` types can now be disposed by using a with statement [PR](https://github.com/DynamoDS/Dynamo/pull/11433)

### 2.10.0
User Enhancements:
* NodeAutoComplete - primitive types display hardcoded list of suggestions [PR](https://github.com/DynamoDS/Dynamo/commit/9b39afa785beeee05754d4c8428068d36145c2c7)
* ViewExtensions can be undocked from the extension sidebar. [PR](https://github.com/DynamoDS/Dynamo/pull/11246)
* ViewExtensions remember their windowed or docked state and position. [PR](https://github.com/DynamoDS/Dynamo/pull/11278)
* RevitAPI dlls are now excluded from compatibility checks to reduce notification noise for users consuming packages. [PR](https://github.com/DynamoDS/Dynamo/pull/11313)
* New nodes! `AnyTrue` and `AnyFalse` [PR](https://github.com/DynamoDS/Dynamo/pull/11329)
* New `Math.Random` nodes that take a seed input parameter - this lets you create repeatable random data sets.[PR](https://github.com/DynamoDS/Dynamo/commit/6ca1e8d62e69ef38d8fdce9aafe6bf4544e07e3f)

API Changes:
* Addition of new base class for ViewExtensions `ViewExtensionBase` which adds a `Closed` hook that can be used to react when an extension's view is closed. [PR](https://github.com/DynamoDS/Dynamo/pull/11260)
* PortModel.DefaultValue setter becomes Public.[PR](https://github.com/DynamoDS/Dynamo/pull/11251)
* Obsolete CompleteCodeBlockList and replace it with a Dictionary in both core and executable. [PR](https://github.com/DynamoDS/Dynamo/pull/11220)
* Add additional constructors for AllChildrenOfType enum node.[PR](https://github.com/DynamoDS/Dynamo/pull/11195)
* Add ASM search API that accepts product install key.[PR](https://github.com/DynamoDS/Dynamo/pull/11261)
* DynamoCLI.exe and DynamoSandbox.exe can now be passed `-hn` flag to control host name - used for analytics.


Bug Fixes:
* Fix a regression in multioutput node preview display. [PR](https://github.com/DynamoDS/Dynamo/pull/11266)
* Fixed a crash when deleting codeblocks containing function definitions.[PR](https://github.com/DynamoDS/Dynamo/pull/11220)
* Fixed a case where CustomNodes did not bind correctly to trace data while replicating. There are additional cases listed in known issues that will be addressed in future releases. [PR](https://github.com/DynamoDS/Dynamo/pull/11244)
* Fixed a crash when calling a hidden static method which should have resulted in a warning instead. [PR](https://github.com/DynamoDS/Dynamo/pull/11238)
* Fixed a bug in codeblock node autocomplete - only show unique class names and hide members which are hidden by others. [PR](https://github.com/DynamoDS/Dynamo/pull/11238)
* Fixed a bug when installing python std library multiple times where path var would overflow. [PR](https://github.com/DynamoDS/Dynamo/pull/11215)
* Fix a visual bug in python documentation when resizing docs browser. [PR](https://github.com/DynamoDS/Dynamo/pull/11263)
* Localize notifications panel. [PR](https://github.com/DynamoDS/Dynamo/pull/11265)
* Improve ASM search logic to fallback to using display name of product instead of uninstall key. [PR](https://github.com/DynamoDS/Dynamo/pull/11261)
* VariableInputNodes like PythonNode can no longer have their default ports accidentally removed. [PR](https://github.com/DynamoDS/Dynamo/pull/11324)
* WebRequest node now sets user agent. [PR](https://github.com/DynamoDS/Dynamo/pull/11325)
* node2Code now escapes string nodes [PR](https://github.com/DynamoDS/Dynamo/pull/11295)
* nodes that should have lacing disabled will not have lacing activated when it's modified as a bulk operation. [PR](https://github.com/DynamoDS/Dynamo/pull/11294)
* Fix sorting for number keys in List.SortByKey [PR](https://github.com/DynamoDS/Dynamo/pull/11241)


Geometry Bugs:
* Fixed a crash when creating an arc or ellipse when doing a projection to a plane.
* Improve robustness of parameter at point on curves.
* Fix curve offset for linear curves - fixes [Github issue](https://github.com/DynamoDS/Dynamo/issues/10852) and [Github issue](https://github.com/DynamoDS/Dynamo/issues/7876), and [forum issue](https://forum.dynamobim.com/t/curve-offset-direction-is-inconsistent/11385)


Known Issues:
* CustomNode instances which use trace/elementBinding rebind to the same data when replicating. This is not a regression.
* Files from Dynamo 2.12 or newer containing selection or dropdown nodes, which are marked `IsInput` fail to open. This will be fixed in a newer version of Dynamo, for other workarounds see this [forum post](https://forum.dynamobim.com/t/faq-my-dyn-dyf-file-from-2-12-2-13-wont-open-in-older-versions-of-dynamo/74049)

Binary Changes:
removal of: 
```
\bin\Assimp32.dll, 
\bin\Assimp64.dll,
\bin\AssimpNet.dll
\bin\Office.dll
\bin\Python.Runtime.NETStandard.dll
\bin\SharpDX.Direct3D11.Effects.dll
\bin\SharpDX.Toolkit.Compiler.dll
\bin\SharpDX.Toolkit.dll
\bin\SharpDX.Toolkit.Graphics.dll
\bin\stdole.dll
\bin\en-US\DynamoPython.resources.dll
\bin\nodes\DSIronPython.dll
\bin\D3DCompiler_43.dll
```
* Removal of empty python project from the Dynamo.All.sln.


### 2.9.0
User Enhancements:
* Dynamo now support ASM 227,226,225 which mean users can run DynamoSandbox on top of Revit 2022 Preview, Revit 2021, Revit 2020
* Dynamo users can now use node autocomplete feature by pressing Alt + left mouse click on any input port to open the node autocomplete UI and look for suggestions to adopt [PR](https://github.com/DynamoDS/Dynamo/pull/11120)
  * The node chosen from the suggestion list will be placed relative to the initial node [PR](https://github.com/DynamoDS/Dynamo/pull/11177)
  * Node autocomplete UI will be placed relative to the input port [PR](https://github.com/DynamoDS/Dynamo/pull/11190)
  * When algorithm fails to provide a suggestion for user, Dynamo will provide built-in inputs as suggestions [PR](https://github.com/DynamoDS/Dynamo/pull/11196)
  * User can search through the suggested nodes using the textblock attached to node autocomplete UI [PR](https://github.com/DynamoDS/Dynamo/pull/11192)
* Nodes' names and descriptions are more descriptive for beginners [PR](https://github.com/DynamoDS/Dynamo/pull/11103)
* Integer slider now support 64bit ints [PR](https://github.com/DynamoDS/Dynamo/pull/10972)
* Operations that may result in an integer overflow in DesignScript code or core nodes now display a warning when one occurs. Learning content also added in right side panel [PR](https://github.com/DynamoDS/Dynamo/pull/11075)
* Point.PruneDuplicates node now perform much faster [PR](https://github.com/DynamoDS/Dynamo/pull/11094), executing 49x faster on our test graph.
* PolyCurve.ParameterAtPoint now perform much faster [PR](https://github.com/DynamoDS/Dynamo/pull/11099)
* Dynamo CLI now support "keepalive" flag to enable loaded extensions to control process lifetime [PR](https://github.com/DynamoDS/Dynamo/pull/11090)
* Right side extension panel can now grow without bounds [PR](https://github.com/DynamoDS/Dynamo/pull/11102)
* New PolyCurve.ByThickeningCurveNormal node introduced with icon [PR](https://github.com/DynamoDS/Dynamo/pull/11101)
* New Solid.ByRuledLoft node introduced with icon [PR](https://github.com/DynamoDS/Dynamo/pull/11165)
* New Solid.Separate node introduced new icon [PR](https://github.com/DynamoDS/Dynamo/pull/11135)
* Equal nodes now have a more precise description [PR](https://github.com/DynamoDS/Dynamo/pull/11123)
* Transformed surfaces are now supported in operations like Surface.TrimWithEdgeLoops [PR](https://github.com/DynamoDS/Dynamo/pull/11130)
* Workspace references extension window is now styled to be more consistent with respect to Dynamo [PR](https://github.com/DynamoDS/Dynamo/pull/11126)
* User can now expect right side extension bar will be visible with the right tab displayed after view extension added [PR](https://github.com/DynamoDS/Dynamo/pull/11168)
* Analytics added for NodeAutoComplete [PR](https://github.com/DynamoDS/Dynamo/pull/11209)
* Analytics added for python operations.[PR](https://github.com/DynamoDS/Dynamo/pull/11208) 

Bug Fixes:
* Fixed a layout issue that in localized env, run button could display incorrectly [PR](https://github.com/DynamoDS/Dynamo/pull/11042)
* Fixed a display issue that in localized env, right side panel handle could display incorrectly [PR](https://github.com/DynamoDS/Dynamo/pull/11057)
* Fixed a display issue that in localized env, certain extension names are not localized [PR](https://github.com/DynamoDS/Dynamo/pull/11066)
* Fixed a crash due to Helix edge double values including PositiveInfinity, NegativeInfinity and NaN [PR](https://github.com/DynamoDS/Dynamo/pull/11031)
* Fixed a bug where the description of Curve.SplitByParameter in the library would show up a description of an obsoleted overload [PR](https://github.com/DynamoDS/Dynamo/pull/11040)
* Fixed a bug where tooltip to preview disabled nodes do not display [PR](https://github.com/DynamoDS/Dynamo/pull/11048)
* Fixed a bug where Dispose() for extensions are called one extra round [PR](https://github.com/DynamoDS/Dynamo/pull/11054)
* Fixed a bug where small icons for custom node do not load correctly [PR](https://github.com/DynamoDS/Dynamo/pull/11063)
* Fixed a crash when weird syntax found in Python code migration [PR](https://github.com/DynamoDS/Dynamo/pull/11080)
* Fixed a bug where pan/orbit state not reflecting correctly to the current session [PR](https://github.com/DynamoDS/Dynamo/pull/11092)
* Fixed a bug where unintended node movement happened after using Ctrl+drag to copy a node [PR](https://github.com/DynamoDS/Dynamo/pull/11089)
* Fixed a bug where long.MinValue in Design Script not parsed correctly [PR](https://github.com/DynamoDS/Dynamo/pull/11122)
* Fixed a bug where unbounded identifiers were not recognized in some binary expressions [PR](https://github.com/DynamoDS/Dynamo/pull/11125)
* Fixed a bug where a parser incompatibility with typed parameters in a function signature when these contained a namespace declaration [PR](https://github.com/DynamoDS/Dynamo/pull/11138)
* Fixed a bug where Python migration assistant not working for integrator who removed IronPython [PR](https://github.com/DynamoDS/Dynamo/pull/11155)
* Fixed a bug where Python migration assistant can be applied when Python3 engine selected [PR](https://github.com/DynamoDS/Dynamo/pull/11158)
* Fixed a bug where point-line geometry when selected does not appear when hidden by mesh geometry (solids and surfaces) [PR](https://github.com/DynamoDS/Dynamo/pull/11163)

Known Issues:
* Node autocomplete can not applied to output ports for now
* Node autocomplete can not be used inside custom node workspaces, and activating it inside a custom node workspace can stop the functionality from working for a session.
* Node placed from node autocomplete UI may be misplaced because of DPI scale value
* Primitive types are excluded from node autocomplete for now because too many results are returned [PR](https://github.com/DynamoDS/Dynamo/pull/11201)
* `Point.PruneDuplicates` may crash if passed an empty list `[]`
* Files from Dynamo 2.12 or newer containing selection or dropdown nodes, which are marked `IsInput` fail to open. This will be fixed in a newer version of Dynamo, for other workarounds see this [forum post](https://forum.dynamobim.com/t/faq-my-dyn-dyf-file-from-2-12-2-13-wont-open-in-older-versions-of-dynamo/74049)

### 2.8.0

User Enhancements:
* Gallery updates introducing Python3 Engine [PR](https://github.com/DynamoDS/Dynamo/pull/11046) 
* Added backwards compatibility messaging for Python3 nodes to Gallery and Documentation Browser [PR](https://github.com/DynamoDS/Dynamo/pull/11036)
* Introduced Python migration assistant to help users migrate their Python2 code to Python3 [PR](https://github.com/DynamoDS/Dynamo/pull/10850)
* Added Python Migration assistant messaging when no code conversions are required between Python2 and Python 3 [PR](https://github.com/DynamoDS/Dynamo/pull/11001)
* Added user messaging to fix errors found in IronPython code before proceeding with code migration [PR](https://github.com/DynamoDS/Dynamo/pull/11080)
* Added Migration Assistant textual support for 'Python Node from String' to sidebar panel [PR](https://github.com/DynamoDS/Dynamo/pull/11055)
* Set/frozenset and dictionary view types in Python3 are marshaled out as lists [PR](https://github.com/DynamoDS/Dynamo/pull/10894)
* Convert tabs to spaces automatically when using CPython3 engine in the Python script editor [PR](https://github.com/DynamoDS/Dynamo/pull/11010)
* Perform a reindentation to convert spaces to tabs after migrating Python2 code to Python3 [PR](https://github.com/DynamoDS/Dynamo/pull/10978)
* Ability to set default python engine to either IronPython or CPython3 [PR](https://github.com/DynamoDS/Dynamo/pull/11088) 
* `Instance.None` syntax is no longer allowed in python3 but migration assistant offers suggestion on how to fix it [PR](https://github.com/DynamoDS/Dynamo/pull/11026)
* Python standard `print` function now logs print messages to Dynamo console for both IronPython and CPython3 [PR](https://github.com/DynamoDS/Dynamo/pull/11000)
* CPython engine supported added to Dynamo For Revit [PR](https://github.com/DynamoDS/DynamoRevit/pull/2608) 
* Opening custom nodes that reference IronPython2 with the `python2obsolete` debug mode turned on displays the python migration warning and info dialog 
* Added UI affordance to disable Python dialog warnings as a way to make them less intrusive
* `dir()` returns the members/attributes of a namespace as expected in CPython3 [PR](https://github.com/DynamoDS/Dynamo/pull/10950)
* Improved python script editor UI, added tooltips for buttons
* Ability to turn on or off whitespace character display in the Python editor window [PR](https://github.com/DynamoDS/Dynamo/pull/10948)
* IronPython engine is now optionally available to Dynamo host integrations and is posted as a separate package on the package manager
* When missing, the IronPython engine package appears as a required dependency that can be installed from Workspace References panel [PR](https://github.com/DynamoDS/Dynamo/pull/10869)
* Implemented Dynamic extension method binding for .NET types called in CPython engine
* Added support to CPython3 engine to return Python class objects from python node
* Added `__dynamoskipconversion__` attribute for Python class authors to use to skip marshaling Python objects as lists [PR](https://github.com/DynamoDS/Dynamo/pull/10974)
* Supported method resolution for an overloaded CLR method in CPython3 when providing mixed `float` and `int` arguments 
* Added support for .NET BigInteger marshaling in CPython3 engine [PR](https://github.com/DynamoDS/Dynamo/pull/10830)
* Added support to CPython3 to decode a .NET IEnumerable or IList from a Python list and a .NET IDictionary from a python dictionary [PR](https://github.com/DynamoDS/Dynamo/pull/10879), [PR](https://github.com/DynamoDS/Dynamo/pull/10865) and [PR](https://github.com/DynamoDS/Dynamo/pull/10868)
* Added support to CPython3 to execute python that references threading and Winforms code
* Curve.ToNurbsCurve node now supports PolyCurves
* `PolyCurve.Curves` and few other geometry nodes like `Curve.Offset` now return exact types instead of base types. See https://github.com/DynamoDS/Dynamo/issues/3451
* Sweep operations now supported for non-G1 (non-tangent-continuous) curves

Bug Fixes:
* Fixed broken anti-aliasing in Dynamo 2.7
* Fixed regression in Dynamo 2.7 in "Isolate Selected Geometry" feature [PR](https://github.com/DynamoDS/Dynamo/pull/11037)
* Fixed crash arising from exception thrown from `ToString` method for a custom type [PR](https://github.com/DynamoDS/Dynamo/pull/10952)
* Fixed crash when undoing and redoing deleted nodes quickly [PR](https://github.com/DynamoDS/Dynamo/pull/11021)
* Fixed issue with node preview hiding when hovering over it when it was wider than the node [PR](https://github.com/DynamoDS/Dynamo/pull/10889)
* Fixed resizing issues with annotation box (node groups)
* Fixed incorrect line number reported for error messages from IronPython nodes
* `Curve.SweepAsSolid` and `Curve.SweepAsSurface` geometry methods are now more robust
* Fixed issue with deleting code written following a function definition in Code Block Nodes did not update output ports
* Appending a path to the `sys.path` environment variable in Python3 now persists only for the scope of the Python node [PR](https://github.com/DynamoDS/Dynamo/pull/10977)
* Added support for undo-redo and copy-paste for some node properties [PR](https://github.com/DynamoDS/Dynamo/pull/11006), and [PR](https://github.com/DynamoDS/Dynamo/pull/11023)
* Fixed issue where node with preview turned off could not be renamed [PR](https://github.com/DynamoDS/Dynamo/pull/10854)
* Fixed a regression introduced in 2.7 in the `Isolate Selected Geometry` feature [PR](https://github.com/DynamoDS/Dynamo/pull/11037)
* Fixed issue in T-Splines geometry where vertices were unexpectedly cloned using `TSplineSurface.PullVertices`
* Fixed an issue with missing line numbers in the error bubble when using CPython3 engine

Known Issues:
* Point and curve geometry, when selected in "Isolate Selected Geometry" mode may at times be occluded (stay un-isolated) by overlapping isolated geometry. This is a regression introduced in 2.7 that stays unresolved in 2.8.
* Python Migration assistant fails to work in Dynamo running in host environments.
* Files from Dynamo 2.12 or newer containing selection or dropdown nodes, which are marked `IsInput` fail to open. This will be fixed in a newer version of Dynamo, for other workarounds see this [forum post](https://forum.dynamobim.com/t/faq-my-dyn-dyf-file-from-2-12-2-13-wont-open-in-older-versions-of-dynamo/74049)

### 2.7.0

User Enhancements:
* Better autocomplete behavior in codeblocks [PR](https://github.com/DynamoDS/Dynamo/pull/10558)
* More consistent multiple definition warnings in codeblocks [PR](https://github.com/DynamoDS/Dynamo/pull/10558)
* More consistent Node2Code in codeblocks for hidden classes [PR](https://github.com/DynamoDS/Dynamo/pull/10558)
* If Dynamo runs out of memory while trying to draw many 3d meshes, it will not crash, but disable 3d preview.[PR](https://github.com/DynamoDS/Dynamo/pull/10535)
* Improved speed of package download via workspace references extension. [PR](https://github.com/DynamoDS/Dynamo/pull/10544)
* Improved speed of UI display for manage packages dialog.
* Improved search speed for package manager.
* Added a new node `String.ToTitle`[PR](https://github.com/DynamoDS/Dynamo/pull/10554)
* Introduces first Python3 interop with Dynamo using PythonNet library.[PR](https://github.com/DynamoDS/Dynamo/pull/10682)
* PythonEngine version label is shown on nodes which execute python. [PR](https://github.com/DynamoDS/Dynamo/pull/10682)
* PythonEditor now has more clear tooltips. [PR](https://github.com/DynamoDS/Dynamo/pull/10822)
* Improved 3d graphics performance utilizing updated Helix and Sharp.DX libraries. 
* Added the ability to select geometry in the background preview and highlight the corresponding node in the graph view. 

API Changes:
* Introduction of Autodesk Analytics into Dynamo Core.
* Introduction of DebugModes using config file.
* Obsoleted `ListRequiredPackageVersions`
* Obsoleted `PackageUtilities `
* Obsoleted `FilterFuturePackages`
* Obsoleted `UpdateCmdLineInterpreter`
* PythonNodes now have a property `Engine`. Be cautious in referencing this as it may change as we iterate on the Python 3 interop.
* Many changes in DynamoCoreWPF related to Helix/SharpDX version. We have determined that these changes should only affect a small number of extensions. We will move forward with these changes to update our aging helix version to a modern one incorporating bug fixes, memory leak fixes, and removing the need for older directX versions on our user's machines which are no longer included in ADSK products, or Windows 10. https://dynamobim.org/dynamo-graphics-updates/
* `System.Collections.Immutable` now added as nuget package dependency. [PR](https://github.com/DynamoDS/Dynamo/pull/10804)
* Nugets updated to include .net 4.8 folder. [PR](https://github.com/DynamoDS/Dynamo/pull/10732)
* Increased testing coverage throughout DynamoCore.
* Increase performance and unify rendering of point and line visualization using shaders. [PR](https://github.com/DynamoDS/Dynamo/pull/10709)
* In `TestMode` Dynamo will no longer log to a file, instead, we log to std.out. [PR](https://github.com/DynamoDS/Dynamo/pull/10651)


Bug Fixes:
* Fixed a bug where `Surface.FlipNormal` lost the trimming edges for the surface. These are correctly retained now.
* Updated Greg binary using new package manager routes for faster querying of individual package version information during download and UI display.[PR](https://github.com/DynamoDS/Dynamo/pull/10564)
* Fixed a problem where custom nodes were unresolved after loading a zero-touch package[PR](https://github.com/DynamoDS/Dynamo/pull/10591)
* Fixed a crash that occurred when dependency ids of a package were null. [PR](https://github.com/DynamoDS/Dynamo/pull/10561)
* Fixed an issue that could keep a Dynamo process stuck open when extension UI was not cleaned up. [PR](https://github.com/DynamoDS/Dynamo/pull/10557)
* Fixed an issue where multiple node entries were added to package contents under manage package dialog.[PR](https://github.com/DynamoDS/Dynamo/pull/10550)
* Fixed a crash that occurred when deleting code block nodes using imperative language. [PR](https://github.com/DynamoDS/Dynamo/pull/10605)
* Fixed an issue where `AND` and `OR` nodes would cause upstream nodes to return null. [PR](https://github.com/DynamoDS/Dynamo/pull/10512)
* Fixed a crash where calling a static method with an instance would crash if the instance was not provided. i.e. `Curve.Patch();` [PR](https://github.com/DynamoDS/Dynamo/pull/10630)
* Fixed an issue where an instance method passed a list containing an empty list did not replicate properly. [PR](https://github.com/DynamoDS/Dynamo/pull/10633)
* Fixed an issue where installing a package could cause a crash.
* Fixed incorrect warning message on unit conversion node.
* Fixed an issue where the geometry library would fail to load if Navisworks or Inventor was installed on the user's machine. [PR](https://github.com/DynamoDS/Dynamo/pull/10621)
* Fixed a crash when XML docs were badly formatted. [PR](https://github.com/DynamoDS/Dynamo/pull/10674)
* Fixed a bug where code block output ports would not update. [PR](https://github.com/DynamoDS/Dynamo/pull/10736)
* Fixed a bug where the DesignScript garbage collector was not called when creating a new workspace. [PR](https://github.com/DynamoDS/Dynamo/pull/10687)
* Fixed an issue where `'` in path caused issues when loading packages. [PR](https://github.com/DynamoDS/Dynamo/pull/10685)
* Fixed a crash in the VM stemming from the transpose function. [PR](https://github.com/DynamoDS/Dynamo/pull/10656)
* Fixed an issue where previously working custom nodes became unresolved. [PR](https://github.com/DynamoDS/Dynamo/pull/10591)

Known Issues:
* Files from Dynamo 2.12 or newer containing selection or dropdown nodes, which are marked `IsInput` fail to open. This will be fixed in a newer version of Dynamo, for other workarounds see this [forum post](https://forum.dynamobim.com/t/faq-my-dyn-dyf-file-from-2-12-2-13-wont-open-in-older-versions-of-dynamo/74049)

Binary Delivery Changes:
2.7 introduces dependencies on 
* `PythonNet`,
* `Python.Included`, 
* `Helix 2.11`,
* `SharpDx 4.0.2`
* In addition to support `PythonNet` DynamoCore now targets .net framework 4.8. https://dynamobim.org/dynamo-now-targets-net-4-8/

* LibG now requires VC2019 c++ redistributables. 
https://visualstudio.microsoft.com/downloads/ _(scroll down other tools and frameworks)_

#### Required Integration Changes
* If your host application defines a pathResolver with a set of default libraries to load `DSCPython` should be added to it to properly support the new CPython3 engine.

### 2.6.2
* Hotfix release to address a security issue for D4R.
* Updated Greg.dll (Package Manager Client) and RestSharp references - verified that downloads from DPM are using TLS 1.2 in Sandbox. [PR](https://github.com/DynamoDS/Dynamo/pull/12804)
* Removed Greg and RestSharp references from LibraryViewExtension and ViewExtensionLibraryTests.

### 2.6.1

User Enhancements:
* Obsoleted Google instrumentation and adopt ADP instrumentation which is consistent with rest of Autodesk products

### 2.6.0

User Enhancements:
* Update DynamoRevit Sample file titles [PR](https://github.com/DynamoDS/Dynamo/pull/10159)
* Close Workspace References Extension automatically when workspace is closed. [PR](https://github.com/DynamoDS/Dynamo/pull/10280)
* Add a new version of NodeLibrary extension to Dynamo that does not require CEFSharp [PR](https://github.com/DynamoDS/Dynamo/pull/10241)
* Default ports now show in italics if enabled. [PR](https://github.com/DynamoDS/Dynamo/pull/10361)
* CodeBlockNodes show line numbers - there is a global option to disable this behavior. [PR](https://github.com/DynamoDS/Dynamo/pull/10362)
* Large performance/memory improvement by avoiding memory allocation for CLR objects on the Dynamo VM heap - as this functionality was not used. [PR](https://github.com/DynamoDS/Dynamo/pull/10026)
* Large (up to 100x) performance improvement in PolyCurve intersection, and improved performance with PolyCurves in general.
* Documentation Browser extension is added to core.
* Nodes which were manually renamed display a tag, and the original name is added to the node description tooltip.

API Changes:

* Obsolete methods on the `HelixRenderPackage` class using Geometry types for setting transforms - in the future this should be done with matrices directly.
* `HandlingEventTrigger` Obsoleted.
* `ToggleIsUsageReportingApproved` Obsoleted.

Bug Fixes:
* Update System.Windows.Interactivity to align with Revit to address an issue where the UI would become unresponsive and NodeViews would not load. [PR](https://github.com/DynamoDS/Dynamo/pull/10170)
* Fix a crash with node2Code [PR](https://github.com/DynamoDS/Dynamo/pull/10305)
* Fix a crash with undo/redo and unresolved nodes. [PR](https://github.com/DynamoDS/Dynamo/pull/10315)
* Update UI around analytics to make options more clear and better respect user's choices. [PR](https://github.com/DynamoDS/Dynamo/pull/10347)
* Fix a crash that could occur if LibG was not loaded.[PR](https://github.com/DynamoDS/Dynamo/pull/10148)
* Fixed a crash that occurred when drawing curves on lowest precision setting.
* Fixed an issue where using the scroll wheel in the node library would stop working.

Known Issues:
* Dummy nodes(unloaded zero touch nodes) and unloaded custom nodes will not have renamed tag displayed. Instead, the tag will be displayed after nodes are resolved.
* Files from Dynamo 2.12 or newer containing selection or dropdown nodes, which are marked `IsInput` fail to open. This will be fixed in a newer version of Dynamo, for other workarounds see this [forum post](https://forum.dynamobim.com/t/faq-my-dyn-dyf-file-from-2-12-2-13-wont-open-in-older-versions-of-dynamo/74049)

Binary Delivery Changes:

### 2.0.4 (Dynamo For Revit)
User Enhancements 
* Update UI around analytics to make options more clear and better respect user's choices. [PR](https://github.com/DynamoDS/Dynamo/pull/10347)
* Large performance improvement when graph contains many nodes and creates Revit elements [PR](https://github.com/DynamoDS/Dynamo/pull/10083)


Bug Fixes:
* Fix A crash when entering a syntax error into a code block node inside a custom node. [PR](https://github.com/DynamoDS/Dynamo/pull/10127)
* Various memory leak improvements in core. [PR](https://github.com/DynamoDS/Dynamo/pull/9993)
* `KeepListStructure` did not work reliably when set on a node using right click menu. [PR](https://github.com/DynamoDS/Dynamo/pull/9182)

### 2.5.2
* Hotfix release to address a security issue

### 2.5.1
* Hotfix release to address an internal issue for AutoCAD vertical integrators

</p>
</details>
<details><summary>2.5.0</summary>
<p>

### 2.5.0
https://github.com/DynamoDS/Dynamo/compare/RC2.4.1_master..RC2.5.0_master?expand=1

User Enhancements:
* Dynamo Integration documentation added to the repo: [here](https://github.com/DynamoDS/Dynamo/blob/master/doc/integration_docs/0_intro.md) (how to add Dynamo to your application) [PR](https://github.com/DynamoDS/Dynamo/pull/10003)
* Improved Stability of LibG (Dynamo geometry). Users should no longer see hangs with large amounts of geometry - where memory use does not increase. 🎉 
* When a package is installed, ZeroTouch nodes which are unresolved will be resolved without reopening the graph. [PR](https://github.com/DynamoDS/Dynamo/pull/10011) 
* UnresolvedNode messages are much more helpful, pointing to the real assembly or type name of the missing node instead of DynamoCore. [PR](https://github.com/DynamoDS/Dynamo/pull/10051)
* `Workspace Dependencies Viewer` renamed to `Workspace References` and tooltips made more clear. [PR](https://github.com/DynamoDS/Dynamo/pull/10155)
* Workspace References Viewer will raise an alert if Dynamo requires a restart to finish uninstalling a package. [PR](https://github.com/DynamoDS/Dynamo/pull/9982)
* Cleanup margins and UI rough edges of Workspace References Viewer extension. 
* Add refresh capability to Workspace References Viewer. [PR](https://github.com/DynamoDS/Dynamo/pull/10046)
* Remove downvote from PackageManagerClient to reduce confusion. [PR](https://github.com/DynamoDS/Dynamo/pull/9950)
* Small performance improvement in preparing data for rendering of geometry. [PR](https://github.com/DynamoDS/Dynamo/pull/10143)
* Add text to Filter button in packageManager UI to make finding this functionality easier. [PR](https://github.com/DynamoDS/Dynamo/pull/10181)
* Deprecate menu item is no longer shown for packages one does not own. [PR](https://github.com/DynamoDS/Dynamo/pull/10091)
* Better interoperation with Python int64 types. [PR](https://github.com/DynamoDS/Dynamo/pull/10096)
* Large performance improvement (order of magnitude) when creating elements in Revit when running a large graph. 🎉 [PR](https://github.com/DynamoDS/Dynamo/pull/10083) 


API Changes:
* LibG no longer requires manual disposal of geometry which goes out of scope in c# or python. This is only required when using threads. See [this forum post](https://forum.dynamobim.com/t/dynamo-geometry-stability-improvements-request-for-feedback/39297) for more info.
* `-gp` flag to load a specific ASM version - useful for those integrating Dynamo into products. [PR](https://github.com/DynamoDS/Dynamo/pull/9949)
* Added `ViewModelCommandExecutive` to expose more ViewModel commands to ViewExtension authors. [PR](https://github.com/DynamoDS/Dynamo/pull/9944)
* Add additional equals node with tolerance. [PR](https://github.com/DynamoDS/Dynamo/pull/10004)
* Added PerformanceBenchmark CI test failure when performance degrades. [PR](https://github.com/DynamoDS/Dynamo/pull/10061)
* Support ASM226, drop ASM 223 support. [PR](https://github.com/DynamoDS/Dynamo/pull/10152)
* Addition of `DummyNodesReloaded` event to `WorkspaceModel` [PR](https://github.com/DynamoDS/Dynamo/pull/10011)
* Update to latest versions of Greg.dll to avoid package upload size limitations and timeouts. [PR](https://github.com/DynamoDS/Dynamo/pull/10095)
* transform_all.bat file used for assembly version generation was made more robust on all visual studio versions. [PR](https://github.com/DynamoDS/Dynamo/pull/10109)
* XMLtoMarkdown project removed. [PR](https://github.com/DynamoDS/Dynamo/pull/10077)
* `Microsoft.Office.Interop.dll` is no longer included in DynamoCore packages. [PR](https://github.com/DynamoDS/Dynamo/pull/10197)
* A new package load location is added where packages can be installed for all users of a machine - this location requires packages to be signed with a valid certificate. [PR](https://github.com/DynamoDS/Dynamo/pull/10221)
* Added API for hiding analytics controls. [PR](https://github.com/DynamoDS/Dynamo/pull/10217)


Bug Fixes:
* Coordinate Systems render with correct colors for each axis.
* Cleanup many viewModel and view memory leaks. [PR](https://github.com/DynamoDS/Dynamo/pull/9993)
* Fix a crash that occurred when users tried to call static functions that did not exist. [PR](https://github.com/DynamoDS/Dynamo/pull/10127)
* Fix list node descriptions.
* Include d3d43Compiler to support background preview of geometry on clean windows 10 installations.[PR](https://github.com/DynamoDS/Dynamo/pull/10110)
* Fix regression in ExtensionLibraryLoader API `LoadNodeLibrary` stopped adding ZeroTouch nodes to library - this is fixed. [PR](https://github.com/DynamoDS/Dynamo/pull/10187)
* Fixed description of `List.Diagonal` `Left` and `Right`
* Fix Crash when python editor was used on workspace that had been closed. [PR](https://github.com/DynamoDS/Dynamo/pull/9988)
* Fix a crash that occurred when `DynamoScheduler` thread is aborted before shutdown is called while LibG Geometry still in finalizer queue. [PR](https://github.com/DynamoDS/Dynamo/pull/10229)
* Signed some binaries which had been missed.

Known Issues:
* Files from Dynamo 2.12 or newer containing selection or dropdown nodes, which are marked `IsInput` fail to open. This will be fixed in a newer version of Dynamo, for other workarounds see this [forum post](https://forum.dynamobim.com/t/faq-my-dyn-dyf-file-from-2-12-2-13-wont-open-in-older-versions-of-dynamo/74049)

Binary Delivery Changes:
* `+ d3dCompiler_43.dll`
* `+ LibG_226_0_0 .dlls`
* `- Microsoft.Office.Interop.Excel.dll`
* `- LibG_223_0_1 .dlls`

</p>
</details>
<details><summary>2.4.1</summary>
<p>

### 2.4.1

Bug Fixes:
* Use invariant culture when parsing hardcoded strings [PR](https://github.com/DynamoDS/Dynamo/pull/10006)
* Dynamo sandbox might not start with NavisWorks Manage 2020 installed [PR](https://github.com/DynamoDS/Dynamo/pull/10021)
* Dynamo sandbox should report exception when it crashes, not crash silently [PR](https://github.com/DynamoDS/Dynamo/pull/10021)

</p>
</details>
<details><summary>2.4.0</summary>
<p>

### 2.4.0
User Enhancements:
* WIP - Enhance the UI of the workspace dependency viewer, including states, installation directly from the extension view and simple conflict resolution. [PR](https://github.com/DynamoDS/Dynamo/pull/9922)
* Publish packages with a marked external application dependency, and filter packages when searching by this value. For example, you can filter all packages that require Revit. [PR](https://github.com/DynamoDS/Dynamo/pull/9850)
* Display these required applications in the package search view. [PR](https://github.com/DynamoDS/Dynamo/pull/9820)
* Make numeric comparisons more predictable by using platform comparison. No longer use a fixed tolerance. [PR](https://github.com/DynamoDS/Dynamo/pull/9735)
* Better warning messages for over indexing or indexing a null. [PR](https://github.com/DynamoDS/Dynamo/pull/9861)
* Update to IronPython 2.7.9 [PR](https://github.com/DynamoDS/Dynamo/pull/9833)


API Changes:
* Core sample files now work complete in sandbox and don't require Revit nodes. Revit specific samples have been created. [PR](https://github.com/DynamoDS/Dynamo/pull/9879)
* Add PackageDependencyState API. [PR](https://github.com/DynamoDS/Dynamo/pull/9803)
* Add PackageInstaller API to ViewExtensions [PR](https://github.com/DynamoDS/Dynamo/pull/9854)
* Sandbox will look for the geometry library in Robot Structural Analysis. [PR](https://github.com/DynamoDS/Dynamo/pull/9884)

Bug Fixes:
* Use UICulture correctly to select localized languages more precisely. [PR](https://github.com/DynamoDS/Dynamo/pull/9876)
* No longer overwrite localized tooltips with data saved in the .dyn [PR](https://github.com/DynamoDS/Dynamo/pull/9907)
* Wrap longer tooltips on ports. [PR](https://github.com/DynamoDS/Dynamo/pull/9813)
* Installing a custom node package missing from a currently open workspace, in automatic run mode might cause a crash - [PR](https://github.com/DynamoDS/Dynamo/pull/9951)
* `Publish Current Workspace` and `Publish Selected Nodes` commands might appear to stop working [PR](https://github.com/DynamoDS/Dynamo/pull/9966)

Known Issues:
* After installing a zero touch package through the workspace dependency viewer, the package will show as `missing` until the graph is reopened.
* Adding or removing nodes does not currently refresh the dependency viewer - you can reopen the graph or reopen the viewer from the view menu to refresh it manually for now.
* Files from Dynamo 2.12 or newer containing selection or dropdown nodes, which are marked `IsInput` fail to open. This will be fixed in a newer version of Dynamo, for other workarounds see this [forum post](https://forum.dynamobim.com/t/faq-my-dyn-dyf-file-from-2-12-2-13-wont-open-in-older-versions-of-dynamo/74049)

</p>
</details>
<details><summary>2.3.2</summary>
<p>

### 2.3.2
* Hotfix release to address a security issue for D4R.
* Updated Greg.dll (Package Manager Client) and RestSharp references - verified that downloads from DPM are using TLS 1.2 in Sandbox. [PR](https://github.com/DynamoDS/Dynamo/pull/12808)
* Removed Greg and RestSharp references from LibraryViewExtension and ViewExtensionLibraryTests.

</p>
</details>
<details><summary>2.3.0</summary>
<p>

### 2.3.0

User Enhancements:
- New Surface Boolean nodes added to the geometry library - these provide a substantial performance improvement when performing 2d boolean operations on surfaces, for example trimmed polygon surface union, which previously required creating and differencing solids.([PR](https://github.com/DynamoDS/Dynamo/pull/9777))
- Prevent packages which contain customNodes which are already loaded in another package from being loaded. This change prevents the case where one package overwrites the contents of another package. ([PR](https://github.com/DynamoDS/Dynamo/pull/9815)) ([PR](https://github.com/DynamoDS/Dynamo/pull/9841))
- graphs saved in version 2.3 now serialize a the `NodeLibraryDependencies` property which currently contains which packages the graph was using when saved. ([PR](https://github.com/DynamoDS/Dynamo/pull/9723))([PR](https://github.com/DynamoDS/Dynamo/pull/9773))
- When a graph is opened with missing package dependencies these are shown in the right side panel. ([PR](https://github.com/DynamoDS/Dynamo/pull/9787))
- PreviewFeature flag with feedback link has been added to make collecting feedback on new experimental features easier and more productive. ([PR](https://github.com/DynamoDS/Dynamo/pull/9822))
- More advanced connector actions ( `select + shift + click output` moves multiple connectors) and (`ctrl + click inputs` duplicates connectors) ([PR](https://github.com/DynamoDS/Dynamo/pull/9585)) ([PR](https://github.com/DynamoDS/Dynamo/pull/9567))
- SetValue dialog (notes and node name editing) is now resize-able ([PR](https://github.com/DynamoDS/Dynamo/pull/9600))
- PackageSearch cannot be started unless package data has been returned from package manager. (Thanks Ryan Porter!) ([PR](https://github.com/DynamoDS/Dynamo/pull/9583))
- Update about box content([PR](https://github.com/DynamoDS/Dynamo/pull/9599))
- PerformanceTool is now added to Dynamo Repo. Watch for a blog post on what you can do with this tool. ([PR](https://github.com/DynamoDS/Dynamo/pull/9604)) ([PR](https://github.com/DynamoDS/Dynamo/pull/9623)) ([PR](https://github.com/DynamoDS/Dynamo/pull/9651)) ([PR](https://github.com/DynamoDS/Dynamo/pull/9703))
- Performance Improvements to the VM up to `20%` in some cases where many functions are replicated over a large list. ([PR](https://github.com/DynamoDS/Dynamo/pull/9665))

API Changes:
- New ViewExtensions side panel on the right side of the Dynamo UI, API is still experimental.([PR](https://github.com/DynamoDS/Dynamo/pull/9786))
- Addition of the `ProfilingSession` and `EnableProfiling` APIs for measuring execution time of nodes([PR](https://github.com/DynamoDS/Dynamo/pull/9667))
- Addition of `NodeExecution` event which is enabled when profiling is enabled - can be used to be notified when each node begins and ends execution. ([PR](https://github.com/DynamoDS/Dynamo/pull/9823))
- Don't reset the user's preference setting for analytics if they have already set it. ([PR](https://github.com/DynamoDS/Dynamo/pull/9666))

Bug Fixes:
- Fix loading of packages which have interdependencies or share ZeroTouch assembly dependencies. ([PR](https://github.com/DynamoDS/Dynamo/pull/9736))
- Dynamo respects the `RunSettings.Enabled` flag when runs are requested.([PR](https://github.com/DynamoDS/Dynamo/pull/9680))
- Auto lacing added to context menu - (Thanks Ryan Porter). ([PR](https://github.com/DynamoDS/Dynamo/pull/9572
))
- `stringFromArray` represents lists in Dynamo 2.0 syntax ([PR](https://github.com/DynamoDS/Dynamo/pull/9745))
- Fix a crash that occurred when a codeblock containing a function definition was deleted if that function definition used default arguments. ([PR](https://github.com/DynamoDS/Dynamo/pull/9528))
- Improve testing cases for replication of mixed type and rank. (There are still some remaining tracked cases) ([PR](https://github.com/DynamoDS/Dynamo/pull/9632))
- customNode element binding has been improved - the specific case is described in ([PR](https://github.com/DynamoDS/Dynamo/pull/9527)) ([PR](https://github.com/DynamoDS/Dynamo/pull/9609))
- hide `return_reserved` in codeblock autocomplete ([PR](https://github.com/DynamoDS/Dynamo/pull/9649))
- Coordinate Systems now display their background preview geometry correctly when the geometry scale factor is changed.

Known Issues:
* Installing a custom node package which contains nodes that are used in the current graph might cause a crash.As a *workaround* put the graph into manual run mode before installing the missing package. This is fixed in 2.4
* `Publish Current Workspace` and `Publish Selected Nodes` menu and context commands do not work - instead use `Publish` and `Publish a Version` commands and manually add the custom nodes you wish to publish. This is fixed in 2.4.
* Files from Dynamo 2.12 or newer containing selection or dropdown nodes, which are marked `IsInput` fail to open. This will be fixed in a newer version of Dynamo, for other workarounds see this [forum post](https://forum.dynamobim.com/t/faq-my-dyn-dyf-file-from-2-12-2-13-wont-open-in-older-versions-of-dynamo/74049)

</p>
</details>
<details><summary>2.0.3</summary>
<p>

### 2.0.3 (hotfix for DynamoRevit 2017 - 2019 users)
- LibrarieJS crash was fixed when loading packages containing many custom nodes ([PR](https://github.com/DynamoDS/Dynamo/pull/9568))
- Many language level fixes cherry picked from 2.2 release: ([PR](https://github.com/DynamoDS/Dynamo/pull/9730)) These changes include:
    * Do not allow indexing into a list or single item with a `[]` operator that is greater than the rank of the list
    * Allow string indexing
    * Fix a case where replication would fail with nested sublists with `null` or `empty lists` as first item in outer list.
    * Lists containing elements of different ranks, but with same type ie. `[[[2]],[1]]` will now replicate correctly. There is still one remaining failing case when the elements are of different types: `[["string"],[1]]`, instead the node will return null.
- Maintain imperative for loop behavior allowing iteration over a single item ([PR](https://github.com/DynamoDS/Dynamo/pull/9431))
 
#### Note: regarding indexing change for single items.
For example in Dynamo 2.0.2 the designScript `100[0];` Would return `100`, but this should have thrown an `indexing exception` as it did in Dynamo 1.3.

If you need this behavior you can still use `List.FirstItem `or `List.GetItemAtIndex`
![image](https://user-images.githubusercontent.com/508936/59789019-04d27b80-929b-11e9-989a-88f6ca0298ae.png)

#### Known Issues:
2.0.3 Sandbox will not connect to the package manager after August 3 TLS cut over. Use a newer sandbox available from https://dynamobuilds.com or use Dynamo from an up to date Revit version.
* Files from Dynamo 2.12 or newer containing selection or dropdown nodes, which are marked `IsInput` fail to open. This will be fixed in a newer version of Dynamo, for other workarounds see this [forum post](https://forum.dynamobim.com/t/faq-my-dyn-dyf-file-from-2-12-2-13-wont-open-in-older-versions-of-dynamo/74049)

</p>
</details>
<details><summary>2.2.1</summary>
<p>

### 2.2.1
 - LibG managed dlls share versioning scheme with Dynamo - ([PR](https://github.com/DynamoDS/Dynamo/pull/9762))


</p>
</details>
<details><summary>2.2.0</summary>
<p>

### 2.2.0
User Enhancements:
- Crash reporting dialog does not automatically populate stack trace.([PR](https://github.com/DynamoDS/Dynamo/pull/9523))
- The render precision preference is now saved between dynamo sessions.([PR](https://github.com/DynamoDS/Dynamo/pull/9562/files))
- Performance improvement related to loading element binding data. Graphs that create lots of elements should run much faster on load than they did before (2 -10x) depending on number of elements created. ([PR](https://github.com/DynamoDS/Dynamo/pull/9465))
- Image capture functionality now creates uniquely named image files.([PR](https://github.com/DynamoDS/Dynamo/pull/9546))


API Changes:
- Python template can be set at Dynamo startup via the API.([PR](https://github.com/DynamoDS/Dynamo/pull/9533))
- Removed support for older versions of Geometry library.([PR](https://github.com/DynamoDS/Dynamo/pull/9518))
- New custom node inputs no longer support spaces in their names. This unifies the parsing of identifier names. 
- `GetGeometeryFactoryPath` will fallback to find older versions of geometry library.([PR](https://github.com/DynamoDS/Dynamo/pull/9493))
- Start delivering debug symbols of DynamoCore (for developers) ([PR](https://github.com/DynamoDS/Dynamo/pull/9617))
 
Bug Fixes:
- Untranslated strings in some geometry nodes were fixed.([PR](https://github.com/DynamoDS/Dynamo/pull/9435))
- `AllowRankReductionAttribute` was enabled on properties of ZeroTouch classes.([PR](https://github.com/DynamoDS/Dynamo/pull/9542))
- Fixed dropdown nodes failing to load correctly when selected item names contained special characters.([PR](https://github.com/DynamoDS/Dynamo/pull/9447))
- IronPython auto complete is faster and provides better hints.([PR](https://github.com/DynamoDS/Dynamo/pull/9402))
- Fix replication over lists where first item is `null` or `empty list` ([PR](https://github.com/DynamoDS/Dynamo/pull/9578)) 

</p>
</details>
<details><summary>2.1.0</summary>
<p>

### 2.1.0

Enhancements:
- Library search performance improvements in general leading to faster search and more accurate key words matching. ([Issue](https://github.com/DynamoDS/Dynamo/issues/5540), [PR1](https://github.com/DynamoDS/Dynamo/pull/9301), [PR2](https://github.com/DynamoDS/Dynamo/pull/9271), [PR3](https://github.com/DynamoDS/Dynamo/pull/9312))
- There is a new Dynamo public nuget available for those who want easy access to localized Dynamo Samples. Please check out [DynamoVisualProgramming.DynamoSamples](https://www.nuget.org/packages/DynamoVisualProgramming.DynamoSamples/)
- CEF component in Dynamo Library updated to v65 to align with Revit version, user should see interaction like scrolling more fluent there
- IronPython updated to v2.7.8, please check out details at [link](https://github.com/DynamoDS/Dynamo/pull/9180). Also note that IronPython is now installed inside DynamoCore folder instead of being system-wise installed.
- DynamoCore finished necessary geometry library update to support newer version of host integration clients, e.g. Revit 2020, Civil 3D 2020
- Any node produce dictionary as output can now connect to Python node, vice versa ([Issue](https://github.com/DynamoDS/Dynamo/issues/3100), [PR](https://github.com/DynamoDS/Dynamo/pull/9296))
- Any node produce dictionary as output can now connect to Zerotouch node accepting IDictionary. ([PR](https://github.com/DynamoDS/Dynamo/pull/9023))
- Dynamo CLI clients now can specify ZeroTouch dependencies before running a graph. ([PR](https://github.com/DynamoDS/Dynamo/pull/9366))
- User will now get a dialog asking them to not use special characters when creating custom nodes, thus prevent crashes in that case. ([PR](https://github.com/DynamoDS/Dynamo/pull/9287))
- Package node migration for Dynamo 2.0+ graphs enabled. ([PR](https://github.com/DynamoDS/Dynamo/pull/9306))

Known Issues:
- Nodes
  - Dictionary links for individual nodes are removed from each node, user can still access Dictionary using the links on startup page
- DesignScript
  - Nested associative blocks inside of imperative blocks causes a crash
  - DesignScript does not support syntax for string literals. This is by design and the use of String node is recommended for string literals for now. Refer to the "Bug Fixes" section of [1.3 Release Notes](https://github.com/DynamoDS/Dynamo/wiki/Release-Notes#13) for an explanation of escape characters and character escape sequences. 
  - There are existing bugs with nodes not replicating properly over nested homogeneous lists with the first element having a rank (dimensionality) smaller than the rank of the element(s) following it. There is also an existing bug with nodes not replicating properly over nested heterogeneous lists (with each element having rank greater than or equal to zero). For example, A nested list containing a list of integers and a list of points would not replicate properly (`[[1,2,3],[p1,p2,p3]]`).

  - There is a known issue with replication failing when the first item in nested list data structure is `[null]` or an `empty list`.  These issues can manifest as replication failing to pass the correct data to nodes, and an error suggesting the correct method cannot be found.
    - _workaround_: use `list.clean` to remove the null or empty lists from your data structure.
![image](https://user-images.githubusercontent.com/508936/54702415-2e99cc00-4b0d-11e9-876c-da38ea338fd4.png)

- .Net 4.7
  - Dynamo now targets .net 4.7 - Microsoft has acknowledged a bug which manifests as a hang when interacting with certain WPF controls when using screen resolution scaling. If you encounter hangs/freezes when using watch nodes, this is likely the cause: https://github.com/Microsoft/dotnet/issues/604. We are evaluating solutions and will review when Microsoft releases an update fixing this issue. In the meantime we have rolled back to some WPF 4.5 algorithms to avoid the issue.
  - DynamoCore public nugets lib paths have been updated to reflect .Net 47 migration, 3rd party developers using 2.1.0 nugets will most likely need to update their project reference settings to continue building the project.
- DynamoRaaS package AKA Dynamo Daylighting Workflows package is no longer supported in DynamoCore by default.
- Files from Dynamo 2.12 or newer containing selection or dropdown nodes, which are marked `IsInput` fail to open. This will be fixed in a newer version of Dynamo, for other workarounds see this [forum post](https://forum.dynamobim.com/t/faq-my-dyn-dyf-file-from-2-12-2-13-wont-open-in-older-versions-of-dynamo/74049)

Bug Fixes:
- Fixed a regression introduced in Dynamo 2.0.2 that crashed Dynamo when launched on a computer without Revit, user should now be able to use DynamoSandbox independently, although geometry nodes are still depending on other Autodesk products being installed for now. ([PR](https://github.com/DynamoDS/Dynamo/pull/9210))
- Node Surface.Join obsoleted, user will be forwarded to use PolySurface.ByJoinedSurface. ([PR](https://github.com/DynamoDS/Dynamo/pull/9399))
- Fixed a bug causing graph with Heterogeneous list update end up hanging Dynamo session. ([PR1](https://github.com/DynamoDS/Dynamo/pull/9408), [PR2](https://github.com/DynamoDS/Dynamo/pull/9334))
- Fixed a bug when entering three dots into a code block node inside a custom node workspace would crash Dynamo. ([Issue](https://github.com/DynamoDS/Dynamo/issues/8911), [PR](https://github.com/DynamoDS/Dynamo/pull/9258))
- Fixed a bug that DynamoRevit 2.x dropdowns produces inconsistent results between Revit versions. ([Issue](https://github.com/DynamoDS/DynamoRevit/issues/2281), [PR](https://github.com/DynamoDS/Dynamo/pull/9367))
- Fixed a bug so that now Dynamo supports namespace conflict resolution inside imperative blocks. ([Issue](https://github.com/DynamoDS/Dynamo/issues/7697), [Forum Issue](https://forum.dynamobim.com/t/dynamo-revit-vs-dynamo-sandbox-studio/13191), [PR](https://github.com/DynamoDS/Dynamo/pull/9252))
- Fixed a bug so that Dynamo no longer crashes on Node2Code of a node having namespace conflicts. ([Issue](https://github.com/DynamoDS/Dynamo/issues/8981), [PR1](https://github.com/DynamoDS/Dynamo/pull/9255), [PR2](https://github.com/DynamoDS/Dynamo/pull/9269))
- Fixed a bug so that putting [IsVisibleInDynamoLibrary] in Dynamo Nodes code still hide node properly in Library. ([Issue1](https://github.com/DynamoDS/Dynamo/issues/8789), [Issue2](https://github.com/DynamoDS/Dynamo/issues/8790). [PR](https://github.com/DynamoDS/Dynamo/pull/9242))
- Fixed a bug so that string indexing re-enabled in Dynamo 2.X. ([Issue](https://github.com/DynamoDS/Dynamo/issues/9383), [PR](https://github.com/DynamoDS/Dynamo/pull/9388))
- Fixed a bug so that Dynamo avoids namespace collisions when collapsing graph to custom node. ([PR](https://github.com/DynamoDS/Dynamo/pull/9330))
- Fixed a bug so that Image.pixels node now read full image without offset. ([Issue](https://github.com/DynamoDS/DynamoRevit/issues/2212), [PR](https://github.com/DynamoDS/Dynamo/pull/9181))
- Fixed a bug so that Keep List Structure selection on node context menu is respected again. ([Issue](https://github.com/DynamoDS/Dynamo/issues/8962), [PR](https://github.com/DynamoDS/Dynamo/pull/9182https://github.com/DynamoDS/Dynamo/pull/9182))
- Fixed a bug so that state changes for the IsOutput and IsInput node will set the graph "needs save" flag. ([Issue](https://github.com/DynamoDS/DynamoRevit/issues/2058), [PR](https://github.com/DynamoDS/Dynamo/pull/9257))
- Fixed a bug so that IsOutput flag and InitialValue are now serialized correctly for Integer Sliders with Dynamo 2.1. ([PR](https://github.com/DynamoDS/Dynamo/pull/8810))
- Fixed a bug so that node preview of CBN with multi output port will now expand with Dictionary output. ([PR](https://github.com/DynamoDS/Dynamo/pull/9020))
- Fixed a bug so that Upstream Geometry Preview enable/disable options are removed in right click context menu as well as other places. ([Issue](https://github.com/DynamoDS/Dynamo/issues/8795), [PR](https://github.com/DynamoDS/Dynamo/pull/9294))
- Fixed a bug so that when Dynamo Player continuously open a graph for edit, view information will stay up-to-date. ([PR](https://github.com/DynamoDS/Dynamo/pull/9443))

</p>
</details>
<details><summary>2.0.2</summary>
<p>

### 2.0.2
New Functionality: 
- Add Refinery support. More details can be found at [link](https://beta.autodesk.com/key/refinery)

Bug Fixes:
- Fix broken behavior of [IsVisibleInDynamoLibrary] attribute with interface and enums, where UI node would not be hidden properly in the Library browser [Github Issue](https://github.com/DynamoDS/Dynamo/issues/8789)
- Fix the bug which created duplicate annotations and notes in custom nodes, resulting in file bloat [Github Issue](https://github.com/DynamoDS/Dynamo/issues/9114)
- Fix List.MaximumItem erroring with mixed types [Github Issue](https://github.com/DynamoDS/Dynamo/issues/9009)
- Dictionary preview now works properly in CodeBlock Nodes
- Fix for incorrect warning displayed with partial multi-output custom node [Github PR](https://github.com/DynamoDS/Dynamo/pull/8928)
- Fix so that library searching now used spaces and special characters properly [Github PR](https://github.com/DynamoDS/Dynamo/pull/8776)
- Fix "bad read of entry . . ." error when downloading some packages, such as Lunchbox. [Github Issue](https://github.com/DynamoDS/Dynamo/issues/8982)

Enhancements:
- Improved security for Package Manager interactions (Compatibility with Transport Layer Security protocol 1.2)
- Dynamo rendering precision now allows for much lower resolution faceting for faster graphics [Github PR](https://github.com/DynamoDS/Dynamo/pull/8929)

Geometry:
- Three T-Splines geometry nodes have been deprecated in favor of new ones. Refer to the [Dynamo Node Changes](https://github.com/DynamoDS/Dynamo/wiki/Dynamo-Node-Changes#134--202) Wiki page for details.

</p>
</details>
<details><summary>1.3.4</summary>
<p>

### 1.3.4

Bug Fixes:
- Fix "bad read of entry . . ." error when downloading some packages, such as Lunchbox. [Github Issue](https://github.com/DynamoDS/Dynamo/issues/8982)

Enhancements:
- Improved security for Package Manager interactions (Compatibility with Transport Layer Security protocol 1.2)

Geometry:
- Three T-Splines geometry nodes have been deprecated in favor of new ones. Refer to the [Dynamo Node Changes](https://github.com/DynamoDS/Dynamo/wiki/Dynamo-Node-Changes#134--202) Wiki page for details.

Known Issues:
- Green Cloud update won't work for 1.3.4 as we already have a version (2.0.1) that's higher than this version. Please go to dynamobuilds.com to download and install 1.3.4 

</p>
</details>
<details><summary>2.0.1</summary>
<p>

### 2.0.1 ###
Bug Fixes: 
- Library search works when special characters are used.
- The library now functions when other Windows services are running. For example, antivirus software no longer has conflicts with the library and performs as expected.
- Comments for Input nodes in custom nodes are now saved to JSON.
- View blocks in custom nodes are correctly serialized after editing and saving custom node properties.
- PolyCurve.ByJoinedCurves works as it did in 1.x. This node has also been updated with a new tolerance parameter.
- File Path node is now compatible with Dynamo Player inputs.

Known Issues:
- pyRevit installs can conflict with ICSharpCode.AvalonEdit.dll in Dynamo 2.0 and cause python nodes to fail. Workaround: Remove pyRevit or update to the latest pyRevit version (4.5) on your machine to make python nodes work again.
- Reverting to Dynamo 2.0 requires registry updates. Please follow the same update instructions found here: http://dynamobim.org/working-with-dynamo-in-revit-2016-and-revit-2019-simultaneously/ 

</p>
</details>
<details><summary>2.0</summary>
<p>

### 2.0 ###
New Functionality: 
- Change from XML based file format to JSON to facilitate future use and reuse of Dynamo graphs in non-Windows, web-friendly environemnts. With the exception of some deprecated functionality as noted below, all information in 1.x files will be preserved and migrated to the new 2.0 format. To prevent data loss, a copy of the 1.x file will be saved in the specified backup location as [original_Name]_xml.dyn.
- A new web-compatible node library that can be reused in other contexts has been introduced
    - Custom nodes and packages will now appear separately from out-of-the-box nodes in the Add-ons section of the library
    - Out-of-the-box nodes have been reorganized in the library to allow for easier browsing
- Nodes without DesignScript equivalents have been renamed without the misleading "dot" notation, e.g., "List.Create" is now "List Create"
- Several DesignScript changes have been made to simplify the language for easier maintenance and increasing legibility. See the [the wiki](https://github.com/DynamoDS/Dynamo/wiki/Dynamo-2.0-Language-Changes) for a list of changes.
- A new Dictionary data type has been introduced to DesignScript, allowing users to index collections of data with Strings (instead of integers) and pass them around as compact custom data objects identified by a “key value”. 
    - The introduction of this new data type also introduces new initialization syntax for for both dictionaries and lists. Dictionaries use the following syntax {key:value}; Lists use the following syntax [value,value,value]
- Python editor improvements including multiple editor window support, re-execution capability from the window, and custom template loading.
- Integer data type promoted to 64 bit
- Addition and update of nodes including:
    - Color Picker node 
    - File.AppendText
    - GetDirectory Contents with recursive access to subfolders
    - Updated ImportExcel node to suppress launching of Excel window
    - Modulo operator (%) now follows the standard behavior of Python, Excel, and Google calculator, returning a modulo which follows the sign of the divisor.
- Introduced new "Auto" lacing option on nodes. Nodes set to "Shortest" lacing in 1.x graphs will automatically be migrated to have "Auto" lacing in 2.0.
- Method resolution errors are more succinct and contextually relevant
- Dynamo Sandbox is delivered with 2.0 installer in "Program Files\Dynamo\Dynamo Core\2"

Deprecated Functionality:
- Redundant nodes have been consolidated. For example, instead of List.Flatten and Flatten, or List.Count and Count, there is simply List.Flatten and List.Count
- Overload nodes that had inputs that varied in rank only have been consolidated.
- Drag and drop of nodes from the library to specific locations in the canvas is no longer supported
- Presets
- Preview Upstream
- Saved pin state of the preview bubble
- NewtonRootFind1DNoDeriv and NewtonRootFind1DWithDeriv 
- Custom nodes cannot be located among out-of-the-box nodes and categories
- Package library locations on disk are no longer automatically migrated from earlier versions to 2.0 package locations.
- Number nodes no longer support range syntax. [Note: 1.x graphs containing number nodes with range syntax will automatically be migrated to code block nodes in 2.0.](https://github.com/DynamoDS/Dynamo/pull/7582)


Dynamo for Revit issues:
- Revit Model Curves, Detail curves, Tags, and Text notes that are selected are no longer automatically rendered in geometry previews.  This is by design to make them consistent with other Revit elements and prevent certain crashes.  Users can still use Element.Geometry and Element.Curve to visualize the curves. Tags and Text notes do not have real geometry to visualize, as they are View specific elements.
- Due to conflicts with the Chromium Embedded Framework (CEF) component found in Revit 2019, the library can scroll erratically.
- Some keyboard shortcuts do not work in Dynamo for Revit 2019.0. These include Ctrl+Z for Undo and Ctrl+C/Ctrl+V for Copy/Paste. 
- When upgrading with the Green Cloud in Revit, two dialogs will appear. In order for the update to occur, you must close Revit before closing the second dialog.

For Package Developers:
- Please consult the list of API changes for any ZeroTouch or NodeModel migrations that will be necessary to implement: https://github.com/DynamoDS/Dynamo/wiki/APIChanges. Additionally, you can utilize this guide to help you with the transition from 1.x to 2.0: https://github.com/DynamoDS/Dynamo/wiki/Update-Packages-from-1.3-to-2.0.
- Introduction of new dictionary and list syntax may cause issues with ZeroTouch inputs, specifically for default arguments. When opening graphs, migration of 1.x lists to new 2.0 syntax will be done for all cases except for default argument attributes in ZeroTouch nodes.

Bug Fixes:
- Previous version of Dynamo accumulated at least 10 mb of memory on open of each graph
- Volume conversion fixed in "Convert Between Units" node

Known Issues:
- For custom nodes, using dot-notation in node Names or Categories will result in additional nested sub-categories. The "." will work as a delimiter to determine the additional hierarchy. This is new behavior in the library for Dynamo 2.0.
- Dynamo 2.0 has a conflict with Revit 2018.2’s implementation of PnID Modeler resulting in a blank library browser pane. This issue is not present in 2018.1 or 2018.3, or Revit 2019, just 2018.2. If you want to use 2.0 with Revit 2018.2, you will need to remove the the manifest file C:\Program Files\Autodesk\Revit 2018\AddIns\PnIDModeler\PnIDModeler.addin
- If the network drive pointed to by “Manage Node and Package paths” is > 1TB in size loading Dynamo may take a minute or more, irrespective of actual package size. We recommend drive size of 100GB or smaller.
- Toggling the freeze state can cause a node to be executed twice after editing a Code Block Node.
- Installers fail to prompt for missing VC++ components which causes Dynamo to silently crash at load time
- Packages that deliver DynamoServices.dll may have corrupted multi-output port nodes; instead of multiple output ports, they will be collapsed into a single output port.
- Some JSON graphs may open and erroneously appears to have unsaved changes as shown by the asterisks in the workspace tab.
- If your workstation contains multiple major versions of Dynamo, e.g, Dynamo 1.x and Dynamo 2.x, Dynamo Player will start with whichever version you select for Dynamo for that session.   
- Custom node libraries that contain the same category and node names result in unexpected library organization.
- Special characters are ignored in the Library Search.
- Namespace conflicts in Imperative Blocks cause unexpected input ports to appear. See the [Github issue](https://github.com/DynamoDS/Dynamo/issues/8796) for more info. To get around this, define the function outside of the Imperative Block like this:
```
pnt = Autodesk.Point.ByCoordinates;
lne = Autodesk.Line.ByStartPointEndPoint;

[Imperative]
{
    x = 1;
    start = pnt(0,0,0);
    end = pnt(x,x,x);
    line = lne(start,end);
    return = line;
};
```

</p>
</details>
<details><summary>1.3.3</summary>
<p>

### 1.3.3 ###
New Functionality: 

- Compatibility with Revit 2019

Known Issues:
- Some keyboard shortcuts do not work in Dynamo for Revit 2019.0. These include Ctrl+Z for Undo and Ctrl+C/Ctrl+V for Copy/Paste.

</p>
</details>

</p>
</details>
<details><summary>1.3.0</summary>
<p>

### 1.3 ###
See http://dynamobim.org/dynamo-1-3-release/ for a full report

New Functionality

Core:
- Geometry Working Range, a solution that adjusts numerical precision to accommodate these large numbers.
- Isolate Selected Geometry 
- A direct link to the Dynamo Dictionary is added at the bottom of help menu popup window for each node. Definitions are currently  available for the out-of-the-box core Dynamo nodes, and we are actively working on Revit nodes.
- Multi-output port re-connect feature using Shift+Left-Click
- Highlight geometry from selection in preview bubbles and watch nodes.
- DateTime.Format: (shout out to Radu Gidei!)

Dynamo Studio:
- Translate (CAD import) functionality now supports 3DM (Rhino) and SAT file formats, in addition to DWG and DXF.  (Additionally, import of FBX, OBJ, STL, and SKP formats are supported, but there is currently limited downstream capabilities with these meshes.)   

Dynamo for Revit:
- Revit allows for duplicate parameter names in a file, and Dynamo is now able to consistently pick between Named or Built-In parameters. 
- Preview Bubbles enabled for Revit Selection nodes
- New Revit nodes: a number of Creation methods for System Families, added access to Global Parameters, and exposed file auditing tools with the Performance Advisor. 

Bug Fixes:
- Fixed line break issue in for group titles, increased group titles font size
- Convert between units now gives correct Hectares for Area conversion
- Fixed File Paths with spaces sometimes converting paths to escaped URI path
- Fixes to Arc.ByCenterPointRadiusAngle, Arc.StartAngle, and Arc.EndAngle
- Fixes to escape character (`\`) behavior and character escape sequences that are similar to C#:
Now there are only certain characters that can be escaped and that qualify as valid syntax. All other character escape sequences are not valid and will result in syntax errors when used in strings in a code block node.
```
\' – single quote, needed for character literals 
\" – double quote, needed for string literals
\\ – backslash
\0 – Unicode character 0
\a – Alert 
\b – Backspace 
\f – Form feed 
\n – New line 
\r – Carriage return 
\t – Horizontal tab 
\v – Vertical quote 
\uxxxx – Unicode escape sequence for character with hex value xxxx
```
Other character escape sequences may have worked in 1.2 but they were really bugs as they were inconsistent with standard escape character rules. 

String node is recommended for the purpose of using string literals as DesignScript doesn't have any native syntax for string literals. 

</p>
</details>

</p>
</details>
<details><summary>1.2.1</summary>
<p>

### 1.2.1 ###

Important Bug Fixes:
- Full Installation of Dynamo for Revit included in the Revit 2017.1 release will no longer remove Dynamo 1.x installations in previous versions of Revit.  Dynamo for Revit 1.2 will now also be installed for any installation of Revit 2015 or 2016 as well.
- Dynamo for Revit is now included in Revit 2017.1 network deployments.
- Dynamo Player no longer takes all of 1 processor when launched.

</p>
</details>

</p>
</details>
<details><summary>1.2.0</summary>
<p>

### 1.2.0 ###

New Functionality : 
- New out-of-the-box Revit functionality, including FaceBased Family creation, Coordinates, Detail Curves, Dimensions, Filled Region, Filters, Location enhancements, Materials, Parameters, Revisions, Rooms, Tag, Text notes, and Element queries.
- New list management tools found on node input ports that can greatly simplify many workflows and reduce the need for List.Map and List.Combine in most places.
- Geometry Preview state of nodes shown in color change

Important Bug Fixes:
- 4 most common crashes identified through crash error reporting have been fixed.  These failures were a combination of divide by zero and Null reference exception thrown from preview and some issues during initialization with Revit, which account for 30% of all reported crashes in Dynamo 1.1.
- Graphs with large vertex counts consume 1 processor when program is idle
- All Elements Of Category fails for Views
- Package Manager Crash and upload fixes
- Custom node can only place family instance(s) in isolation. Multiple use of same CN on graph results in 'last node wins'
- Number from Feet and Inches rounds input text incorrectly and output is confusing
- Circle.ByBestFitThroughPoints is always horizontal
- Preview Control Crash when deleting ObjectSelector node before running completed
- Crashes with adjacent install of some Autodesk products
- Solid By Sweep 2 Rails incorrect with rotated NURBS curve
- Opening dyn file whose dyn extension is missing corrupts Dynamo
- Arc.ByStartPointEndPointStartTangent doesn't work well with all Tangents
- Graphs with large vertex counts consume whole processor when program is idle
- CoordinateSystem Scale methods do not work
- Add option to Curve.ByBlendBetweenCurves to create G2 continuous blend curves

</p>
</details>

</p>
</details>
<details><summary>1.1.0</summary>
<p>

### 1.1.0 ###

New Functionality : 
- A whole new bunch of Library added for T-Spline Nodes. You can turn on this option from Settings to view the T-Spline nodes in Library. T-Splines modelling technology is now exposed in Dynamo to enable new organic and freeform geometry creation tools. There are approximately 150 new nodes that are a subset of the existing geometry library. Since this is an advanced functionality that may be useful only in certain non-standard workflows these nodes by default will be hidden in the library and will not interfere in node search results unless explicitly turned on in the Settings -> Experimental menu. The new functionality offers a wide range of capabilities to create and edit T-Spline surfaces and also conversion to and from NURBS and meshes.
- New notification center provides you with more details on system crashes and errors, such as when DLL incompatibilities between Dynamo and other Revit Addins are detected at startup
- New Settings menu option to Show or Hide Preview Bubbles
- We have fixed the long pending issue of Screen Capture, now it doesn't matter how big your graph is, everything will be visible  at whatever zoom level you are at when you use Export Workspace as Image.

Important Bug Fixes: 
- Element Binding (the ability of Dynamo to track and modify rather than duplicate or replace elements in Revit) had some regressions in Revit 2017.  These are fixed.
- Freeze does not delete elements created in Revit anymore.
- Fixed issue related to FamilyInstance.SetRotation, now you can use this node with Run Automatic mode as well and your first instance won't get placed randomly in a different location and crash issues have been addressed
- Fixed long pending issue with Importing series of Swept Solids, Now while after importing all Surfaces are there. 
- Localization crash fixes with Norwegian, German and French
- Dynamo for Revit no longer crashes at startup with non-compliant Views (not 3D)
- When selecting any labeled item only that item's label gets displayed, no additional labels are displayed
- Fixed errors on Code Block Nodes and String Nodes that are published to Web and accessed from the Customizer view
- Read-only nodes and directories can now be loaded in Dynamo.
- Mapping flatten nodes and flatten on single values no longer replaces data with null values
- Arc.ByStartPointEndPointStartTangent no longer fails using a normalised vector
- Direct Shape now recognizes material input properly
-  /verysilent install of Dynamo for Revit now completes without user interaction
-  Fixed crash with closed curve as input to Surface.ByLoft
-  Dot product no longer returning erroneus scalars
-  Zero radius and related bad geometry errors no longer create crash 
-  Turning off "Revit Background Preview" no longer turns off "Background Preview" on relaunch of Dynamo.
 
Other Changes: 
- Now once you add a new path for Package location then all the packages from the new path will get loaded without relaunching Dynamo.
- We have improved the preview bubble for its Pin and hover over related issues.
- Updated the compact view of the preview bubble to display information about the number of items in an output list.
- Quick Access to "Getting Started" from Help menu
- From this release, we stopped migrating of 0.6.3 and 0.7.0 files. If your old files contain nodes from above two releases then you have to open those files on an earlier version (till 1.0.0) and the save them. 

Known Issues:
- Installing Dynamo 4 Revit 1.1 Will require a reinstallation of Dynamo Studio with Studio 1.1 (1.0 and 1.1 cannot co-habitate).  This issue will not happen in the future, when Future Dynamo Core installation will work with older versions of Products. 
- Simplification of some overload methods will result in minor changes in behavior.  Please see this document for specific nodes affected: https://github.com/DynamoDS/Dynamo/wiki/Dynamo-Node-Changes

</p>
</details>

</p>
</details>
<details><summary>1.0.0</summary>
<p>

### 1.0.0 ###

- API Stabilization:  1.0.0 is a commitment to stable code that allows for smoother and more reliable movements from one version to another.  To more clearly express this, we have been moving to “semantic versioning” to illustrate the nature of changes in each release. We will be using the fairly standard version naming with an x.y.z system, where x incrementing represents breaks to the API (requiring developer refactors), y indicates changes that are still backwards compatible, and z are smaller bug fixes.  Package creators and maintainers are encouraged to assess changes to the previous code, which can be found here  

  https://github.com/DynamoDS/Dynamo/wiki/Dynamo-Node-Changes  

  https://github.com/DynamoDS/Dynamo/wiki/API-Changes
- Graphics performance enhancements:  see this post for details  
  https://github.com/DynamoDS/Dynamo/pull/6356
- Documentation: Along with new sections of the DynamoPrimer (http://DynamoPrimer.com), we have started an online documentation of the Dynamo API with a searchable index of public API calls for core functionality. This will be expanded to include regular nodes and Revit functionality.  http://dynamods.github.io/DynamoAPI/
- Licensing:  Dynamo Studio is now using a new version of the Autodesk installer that allows for easier access to network and token flex licensing tools
- Install:  we have created a separate installation for "core" Dynamo functionality, those tools used by all implementations of Dynamo, and Revit, and Studio installations.  This allows for the sharing of a common core of Dynamo code and packages.
- List Management:  Changes to "replication" or automated matching of different data streams in nodes and Code Block nodes eliminates the need for List.Map and List.Combine in many situations
- Send to Web: formerly known as Share Workspace, we have improved the ability to view and interact with Dynamo online with Customizers
- File Export:  Users can now author DWG files in the Translation section of Dynamo Studio.
- Direct Shape:  Dynamo in Revit 2017 can now take advantage of faster and more sophisticated direct shape creation.  In most cases, solid and surface geometry can be sent directly into the Revit environment as smooth (rather than tesselated) surfaces and solids, categorized to whatever is needed.  In the cases where a smooth element cannot be created, a tesselated (mesh) object is created, as was the case previously.

Bug Fixes
- An extensive list can be found here: http://dynamobim.org/incoming-bug-fixes-for-dynamo-1-0-0

Known Issues
- Listed here: https://github.com/DynamoDS/Dynamo/wiki/Known-Issues

</p>
</details>

</p>
</details>
<details><summary>0.9.1</summary>
<p>

### 0.9.1 ###

Dynamo Core
- Direct manipulation: Sometimes numerical manipulation isn’t the right approach. Now you can manually push and pull Point geometry when in navigating in the background 3d preview.
- Freeze Functionality: When you have long running portions of your graph, or don’t want to export data to other applications, or want to debug some logic, don’t unplug your nodes. Now you can suspend execution of specified nodes in the graph by using Freeze in the right-click contextual menu
- Search Enhancements: Only look at the node libraries you want to with new filtering tools.  See more options at once by using a compact view, or get more information with the detail view.
- Zoom re-center: Select a node, then zoom and recenter your orbit on it in the 3d Preview Navigation
- CNtrl-drag:  Copy/Paste nodes in a familiar way
- Add comments to custom node inputs and full default states for complex data types
- More forgiving DesignScript syntax:  Users can now write instance methods (ex. MyCurve.PointAtParameter(0.5)) as Static Methods (ex. - Curve.PointAtParameter(MyCurve, 0.5))

Known issues
- No backwards compatibility with 0.9.0 and before. This is due to neccessary changes to the Dynamo API in advance of 1.0. These changes can be found in the [API Changes](https://github.com/DynamoDS/Dynamo/wiki/API-Changes) document
- In some situations, placement of Adaptive components requires a change in list structure.  The AC placement nodes now expect to receive lists of lists of placement coordinates.  In the past, the nodes expected to only place one AC, now it expects to place many. If you are going to only place a single component, it needs to be nesting into a list.
- With Win10 the Dynamo Background Preview is blank. If your Win10 workstation contains a graphics card that used to work with Dynamo running Win7 or 8 and you experience an inability to render graphics you may wish to consult:

  https://github.com/helix-toolkit/helix-toolkit/issues/257#issuecomment-194145932

Dynamo Studio
- Share your work online:  Share interactive parametric models online.  Just publish your Dynamo graph and send a link to your colleagues or the whole world.  People can view and interact with your designs in a regular web browser with no Dynamo installed
- ImportExport: Read directly from DWG files and only pull out those pieces of the file that you want.  
- When a user downloads a dyn from the Customizer (or Shared Workspace), the dyn's Run setting is automatically set to "Manual". This may be confusing to some users when they open the dyn in Dynamo and see all Nulls in the outputs: simply click the Run button.
- Users have been reporting that the Customizer (Shared Workspaces) functionality is missing in Studio 0.9.1. If this is happening to you, please try uninstalling Studio 0.9.1 and reinstalling it. We are aware of the bug and a fix will be available soon. Please reach out to us if you experience any other related issues.


Dynamo for Revit
- Batch placement of adaptive components : Huge improvements to the speed and reliability of placing large numbers of adaptive components. Note that the nodes now expect lists of lists as inputs, so you may have to update your 9.0 graphs.

</p>
</details>

</p>
</details>
<details><summary>0.9.0</summary>
<p>

### 0.9.0 ###

Create DirectShape Elements in Dynamo
- You can now wrap meshes, solids, and surfaces in a DirectShape and place it into your Revit Model

Library Enhancements
- The library is now organized in a tree view to make it easier to find the nodes you want. Node types have also been color-coded to make it easier for you to locate create, action, and query nodes in the library

Manage Custom Node and Package Paths  
- Add paths to makes nodes and packages show up in the library

Node Layout Cleanup Improvements
- Clean up layouts considering groups as a whole or clean up layouts within groups

Background Preview works on Remote Desktop and Parallels
- For remote systems with GPUs and virtual machines with hardware-acceleration, background preview is now visible.

Additional Updates and Improvements
- New Chapters and expansion of the [Dynamo Primer](http://dynamobim.com/learn/)
- Easier to read Search Results 
- Node to Code Stabilization
- Improved 'Canvas Snapshot' functionality
- Move to .NET 4.5
- Lots of bug fixes

</p>
</details>

</p>
</details>
<details><summary>0.8.2</summary>
<p>

### 0.8.2 ###

Local Network Package and Definition location 
- use a common shared network folder within an office environment.

Preset Graph States
- Keep track of different states of your graph and develop design options with Presets, found in the Edit menu

Color on surfaces
-	Square arrays of color can now be applied to surfaces with the Display.BySurfaceColors node

Node2Code
-	Select groups of nodes and automatically create Code Block Nodes from the selection
-	Known issues that we will continue to work on

Search/Browse
-	Tooltips and search algorithm improvements for in canvas search (via right click)

Localization 
- Now localized to 12 languages (Dynamo for Revit and Dynamo standalone)
- Define the localization for Dynamo standalone [Instructions here](http://dynamobim.com/multilingual-dynamo/)

Documentation
- 4 New Chapters for the [Dynamo Primer](http://dynamobim.com/learn/)
- New and updated [Nuget packages for developers](https://www.nuget.org/packages?q=DynamoVisualProgramming)

Command Line Interface
-	DynamoCLI now available for executing non-Revit Dynamo graphs

Package Manager
- Publish a package locally from Dynamo for Revit

Known Issues
- Current list of [known issues](https://github.com/DynamoDS/Dynamo/wiki/Known-Issues)

</p>
</details>

</p>
</details>
<details><summary>0.8.1</summary>
<p>

### 0.8.1 ###

New Graphics pipeline
- Modernized geometry visualization capabilities to take more advantage of graphics hardware.
- Color: Dynmo now can represent colored geometry.  Check out the Display.ByGeometryColor capabilities. 
- See http://dynamoprimer.com/04_The-Building-Blocks-of-Programs/4-5_color.html
- Known issues for graphics hardware https://github.com/DynamoDS/Dynamo/wiki/Known-Issues

Graph Management
- Add Groups to your graph organization from the right click menu
- See http://dynamoprimer.com/03_Anatomy-of-a-Dynamo-Definition/3-4_best_practices.html 

Excel
- Improved handling of Excel.Read, including more robust management of null values and ragged lists
- Excel.Read now has a ReadFromFileAsString toggle, to preserve text imputs if desired
- Excel.Write now has the option to completely overwrite data in a sheet, or only the affected cells
- Excel.Write ignores popup messages 

Lists
- List.Transpose now keeps indices of lists consistent
- List.Clean removes null and empty lists from a given list, with or without preserving indices
- IF nodes will now lace over test input. Example, list with inputs {true, false, true}, {1,2,3}, {a,b,c} will result in {1,b,3}.  Previously, result would be {{1,2,3},{a,b,c},{1,2,3}}.  See submission https://github.com/DynamoDS/Dynamo/pull/4464

Revit
- FamilyInstance.SetRotation node

Localization
- Dynamo for Revit is now localized based on the Operating System locale.  

UI
- Control the preview state of multiple nodes at once in right-click menu
- Node port tooltips now show default inputs
- In canvas search available via Shift-DoubleClick and Right-Click
- Drag and drop nodes from the browser
- ExportToSAT now has units control
- Backup files are now created to recover lost work.  Backup folder location available in the Start page

Known Issues
- Current list of [known issues](https://github.com/DynamoDS/Dynamo/wiki/Known-Issues)

</p>
</details>

</p>
</details>
<details><summary>0.8.0</summary>
<p>

### 0.8.0 ###

#### New Features
User interface:
- More visually understandable and scannable node functionality with icons in the node library
- Expanded tooltip information in the node browser
- Improved keyword search capabilities

Custom Nodes:
- Lacing for Custom Nodes
- Default Values for Custom Nodes
- Type input tooltips for Custom Nodes

Localization:
- Unicode (Special Character) handling in Code Block Nodes and Data exchanged with other applications (like getting and setting Revit parameters)

Geometry
- Fillet and Chamfer for Solids and Polysurfaces
- New Mesh tools available on the Package Manager from MeshToolkit

Units
- Overhaul of the existing 0.7 Units handling for more legible interactions.  Details here:  http://dynamobim.com/units-in-dynamo-0-8-2/

Run Auto
- default state for new documents
- Run state is now saved per file (rather that set per session)

Development
- Revit libraries have been seperated out and now live in their own repository: https://github.com/DynamoDS/DynamoRevit
- Refactoring to provide a strong separation between what a Dynamo graph is and how it is displayed. This makes it easier for users to write powerful nodes, and for us to move the Dynamo platform forwards. https://github.com/DynamoDS/Dynamo/pull/3449

#### Fixes:
Namespace Collisions:
- Existing Code Block Nodes no longer affected by name collisions with functions that come from installed packages. For instance, Point.ByCoordinates in a Code Block Node was affected by a collision with a Point. operation in the popular Rhynamo package and would throw an error saying “Warning: Dereferencing a non-pointer. Dereferencing a non-pointer.”

Hardware Acceleration in Revit 2015
- Hardware Acceleration was turned off when running in Revit 2015.  Graphic speed and clarity is greatly improved

#### Notes:
- 0.8 is in a new folder structure to enable side by side installs with 0.7.  There is a one time only copy/paste of existing Packages from the 0.7 folder to 0.8 for your convenience

#### Known Issues
- Current list of [known issues](https://github.com/DynamoDS/Dynamo/wiki/Known-Issues)

</p>
</details>

</p>
</details>
<details><summary>0.7.5</summary>
<p>

### 0.7.5 ###

#### New Features
- SAT files read from disk can be automatically updated in Dynamo graph using Geometry.ImportFromSAT
- Floor creation for structural types is now supported

#### Fixes
- Element.Geometry and Element.Face no longer crashes when used in Revit 2015 when executed on large groups of Revit geometry.
- Upgraded Excel.Write nodes no longer show as “Unresolved”.
- View.ExportAsImage will now export views other than default {3d}
- Dynamo does not conflict with other addins.  Previously, Dynamo would fail to launch in Revit when Unifi, Maxwell, Enum, or Kiwi Bonus Tools or a few other add-in were installed on Revit 2015.
- Users can now run Dynamo as an external program for debugging libraries in Visual Studio
- Better error messaging in Code Block Nodes
- modelcurve.bycurve no longer creates duplicate elements when adding to an array
- Copy/Paste of nodes now maintains lacing setting
- Many more bug fixes

#### Known Issues
- Current list of [known issues](https://github.com/DynamoDS/Dynamo/wiki/Known-Issues)

</p>
</details>

</p>
</details>
<details><summary>0.7.4</summary>
<p>

### 0.7.4 ###

#### New features
- Automatic update of Dynamo from changes to files on disk.  Use File.FromPath nodes to drive changes from external files like Excel, images, and text files.  Files being read from disk are not locked, so you can edit them on the fly.
- Added hooks to allow for Dynamo for Structural Analysis (additional Package) workflows with Autodesk Robot.
- LoopWhile node for iterative workflows
- Package Manager sync and display improvements
- Easier to use Structural Framing nodes
- List.UniqueItems now works on Revit elements, strings, numbers, and geometry and also handles null values.
- Migration tools for 3rd party Library loading
- View selection via a dropdown

#### Bug fixes
- Improvements to Autocomplete (Autocomplete is off for comment areas, better handling of conflicts with 3rd party library class names, commit for autocomplete only with tab, enter, dot and single left clicking)
- Crash fixes for Package Manager
- Libraries loaded from disk or packages now only exposed needed nodes
- Changing Lacing triggers re-execcution of the graph
- Consistent notation for booleans (true/false)
- Import instance does not create multiple instances when regenerated
- Code Block Node output port positioning improvements
- GroupByKeys, List.Map, List.Scan fixes
- Surface.byLoft and Solid.byLoft fixes
- Error message improvements
- Changing location in revit is not picked up as a document change in Dynamo
- Custom node creation fixes (crash and bad input ports on creation)
- Curve extraction from surfaces now works on all surfaces
- Revit element creation and modification improvements, particularly around Views and Levels

</p>
</details>

</p>
</details>
<details><summary>0.7.3</summary>
<p>

###0.7.3 ###

#### New features
- Autocomplete in Code Block Nodes
- Share user-created binaries (.dll files) through the Package Manager
- Share sample content (.rvt, .rfa, .dyn files and more) through the Package Manager

#### Bug fixes
- Improvements to the core threading model (Scheduler)
- Reduced incidence of unresponsive graph
- Better error messages
- clearing and updating error messages
- Many small geometry improvements/fixes

</p>
</details>

</p>
</details>
<details><summary>0.7.2</summary>
<p>

### 0.7.2 

#### Incremental Release with: 
- Significant Stability Improvements
- More robust interaction with Revit elements
- Fixes to many small geometry tools
- Installer overhaul

#### Some specifics 
- Preview Geometry in Revit (2015 Sundial Release only)
- Smaller download
- Directly open Samples folder from Help menu
- Object type is properly labeled on nodes for geometry outputs
- Improved documentation for 3rd party developers
- Advanced Tutorial Content
- Vast Regression Testing overhaul
- Solid.DifferenceAll(take one solid and get the Boolean difference with it versus a list of other solids0
- Copy Lacing and Nickname settings when copy/pasting
- List.UniquItems now works for geometry elements
- Improved handling of large numbers of geometric elements
- Improved Align Selection
- Improved converting Revit Walls to Dynamo geometry
- Improvements to search speed
- Improved handling of updates to 0.6.3 packages
- Improvements to If node uses in custom nodes
- Fixed Vasari-specific compatibility issues
- Fixed Model Line creations from Dynamo curves
- Fixed Surface.ByPatch error with closed polycurve
- Fixed Solid.ThinShell
- Fixed crashes in Revit document switching
- Fixed Mesh improperly scaled when extracted from Topography
- Fixed Curve.TangentAtParameter on curve from offset Polycurve crashes Dynamo
- Fixed crash using PolyCurve.Offset
- Fixes to Curve.Project behavior
- Fixes to Curve.PullOntoPlane behavior
- Fixed StructuralFraming.Location
- Fixed CBN not being parsed as a culturally invariant string
- Fixed Background preview level of detail for curves
- Fixed Copy/Paste of Code Block node problems
- Fixed nested List.Map
- Fixed Lacing issues on many nodes
- Fixed for Integer/Double interactions
- Fixed negative values in range expressions
- Fixes to multi-output nodes (Raybounce node and others)
- For more fixes, see https://github.com/DynamoDS/Dynamo/issues?q=is%3Aclosed+is%3Aissue+sort%3Aupdated-desc

#### Back office Improvements:
- Installer can now run silently for custom deployments
- MVVM refactoring: Standard Code separation and formatting for greater legibility and code reusability
- Separation from Revit dependencies for easier porting of Dynamo to new applications
- Recursion:  ScopeIf node for use in recursive custom node workflows (experimental)

</p>
</details>

</p>
</details>
<details><summary>Older Releases</summary>
<p>

### Older Releases
[Archive of Release Fixes and Improvements](https://github.com/DynamoDS/Dynamo/wiki/Archive-of-Release-Fixes-and-Improvements)

</p>
</details>