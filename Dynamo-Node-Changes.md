This document highlights changes made to node names and their parameters.

##1.0.0
- `Geometry` - Node name changes:

   - `Vector.AngleBetween(otherVector)` is now `Vector.AngleWithVector(otherVector)`
   - `Vector.AngleBetween(otherVector, rotationAxis)` is now `Vector.AngleAboutAxis(otherVector,rotationAxis)`

   - `EllipseArc.ByPlaneRadiiStartAngleSweepAngle` is now `EllipseArc.ByPlaneRadiiAngles`

   - `Curve.ParameterSplit(parameter)` is now `Curve.SplitByParameter(parameter)`
   - `Curve.ParameterSplit(parameter[])` is now `Curve.SplitByParameter(parameter[])`
   - `Curve.PointAtDistance` is now `Curve.PointAtSegmentLength`
   - `Curve.ParameterAtDistance` is now `Curve.ParameterAtSegmentLength`
   - `Curve.PlaneAtDistance` is now `Curve.PlaneAtSegmentLength`
   - `Curve.DistanceAtParameter` is now `Curve.SegmentLengthAtParameter`
   - `Curve.CoordinateSystemAtDistance` is now `Curve.CoordinateSystemAtSegmentLength`
   - `Curve.LengthBetweenParameters` is now `Curve.SegmentLengthBetweenParameters`
   - `Curve.ParameterTrim` is now `Curve.TrimByParameter`
   - `Curve.ParameterTrimStart` is now `Curve.TrimByStartParameter`
   - `Curve.ParameterTrimEnd` is now `Curve.TrimByEndParameter`
   - `Curve.ParameterTrimInterior` is now `Curve.TrimInteriorByParameter`
   - `Curve.ParameterTrimSegments` is now `Curve.TrimSegmentsByParameter`

- `Geometry` - Deprecated nodes (old files using these nodes will continue to work):

   - `DivideEqually` (Use `PointsAtEqualSegmentLength` and `SplitByPoints` for equivalent functionality)
   - `DivideByDistance` (Use `PointsAtEqualChordLength` and `SplitByPoints` for equivalent functionality)
   - `DivideByLengthFromParameter` (Use `PointsAtSegmentLengthFromPoint` and `SplitByPoints` for equivalent functionality)
   - `DivideByDistanceFromParameter` (Use `PointsAtChordLengthFromPoint` and `SplitByPoints` for equivalent functionality)

