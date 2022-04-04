### Dynamo Core
* Dynamo now serializes a new `NodeInputData.Type2` property on graph Inputs - this should be used instead of `Type`
* Deprecated `NodeModel.ToolTipText` in favor of `NodeModel.Infos`

### ProtoGeometry
* New method `Curve.SweepAsSolid(Curve path, bool cutEndOff)` replaces method `Curve.Solid SweepAsSolid(Curve path)`, now deprecated.
* New method `Surface.BySweep(Curve profile, Curve path, Boolean cutEndOff = false)` replaces `Surface.BySweep(Curve profile, Curve path)`, now deprecated. 
* New method `Solid.BySweep(Curve profile, Curve path, Boolean cutEndOff = false)` replaces `Solid.BySweep(Curve profile, Curve path)`, now deprecated. 

