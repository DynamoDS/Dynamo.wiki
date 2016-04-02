This document highlights changes made to node names and their parameters.

##1.0.0
- `Geometry`
   - `Vector.AngleBetween(otherVector)` is now `Vector.AngleWithVector(otherVector)`
   - `Vector.AngleBetween(otherVector, rotationAxis)` is now `Vector.AngleAboutAxis(otherVector,rotationAxis)`
   - `EllipseArc.ByPlaneRadiiStartAngleSweepAngle` is now `EllipseArc.ByPlaneRadiiAngles`