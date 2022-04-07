### DynamoCore
* Dynamo now serializes a new `NodeInputData.Type2` property on graph Inputs - this should be used instead of `Type`
* Deprecated `NodeModel.ToolTipText` in favor of `NodeModel.Infos`
* `ProtoCore.RuntimeStatus.Warnings` now returns a `List` of `WarningEntry` instead of an `IEnumerable`

### DynamoCoreWpf
* Removed `Dynamo.ViewModels.StyleItem` from DynamoCoreWpf.dll in favor of `Dynamo.Configuration.StyleItem` in DynamoCore.dll
* `Dynamo.ViewModels.PreferencesViewModel.AddStyleControl` now returns `Dynamo.ViewModels.StyleItem` instead of `Dynamo.Configuration.StyleItem`
* `Dynamo.ViewModels.PreferencesViewModel.StyleItemsList` member type changed from `ObservableCollection<StyleItem>` to `ObservableCollection<GroupStyleItem>`
* `PythonNodeModelsWpf.ScriptEditorWindow.CachedEngine` now returns `string` instead of `PythonEngineVersion` 
* `PythonNodeModelsWpf.ScriptEditorWindow.AvailableEngines` now returns an `ObservableCollection` of `string` instead of a collection of `PythonEngineVersion`

### ProtoGeometry
* New method `Curve.SweepAsSolid(Curve path, bool cutEndOff)` replaces method `Curve.Solid SweepAsSolid(Curve path)`, now deprecated.
* New method `Surface.BySweep(Curve profile, Curve path, Boolean cutEndOff = false)` replaces `Surface.BySweep(Curve profile, Curve path)`, now deprecated. 
* New method `Solid.BySweep(Curve profile, Curve path, Boolean cutEndOff = false)` replaces `Solid.BySweep(Curve profile, Curve path)`, now deprecated. 

