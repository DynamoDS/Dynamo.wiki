- **`ModelBase.Serialize(XmlDocument, SaveContext)`** method - No longer marked as obsolete
- **`ModelBase.Deserialize(XmlElement, SaveContext)`** method - No longer marked as obsolete
<br>

The following code that was marked as **_obsolete_** has now been removed
<br>



- **`IPreferences.IsBackgroundPreviewActive`** property - Use `BackgroundPreviews` collection instead
- **`PreferenceSettings.IsBackgroundPreviewActive`** property - Use `BackgroundPreviews` collection instead
<br>


- **`PackageManagerClient.PackageContainsBinariesConstant`** field - Package binary detection now uses the `contains_binaries` field from the database
- **`PackageManagerClient.PackageContainsPythonScriptsConstant`** field - Package Python script detection now uses database fields
<br>


- **`ProtoScript.Runners.HydrogenRunner`** class - Legacy runner no longer supported
- **`ProtoScript.Runners.DeuteriumRunner`** class - Legacy runner no longer supported
<br>


- **`Preloader.LibraryVersion`** enum - Use `System.Version` instead to specify geometry library versions
- **`Preloader.Version`** property - Use `Version2` property instead
<br>


- **`FileSystem.ReadImage(string path, int xSamples, int ySamples)`** node - use `File.FromPath -> Image.ReadFromFile -> Image.Pixels` instead
- **`FileSystem.LoadImageFromPath(string path)`** node - use `File.FromPath -> Image.ReadFromFile` instead
- **`FileSystem.ReadText(string path) `** node - use `File.FromPath -> File.ReadText` instead
- **`FileSystem.WriteImage(string filePath, string fileName, Bitmap image)`** node - use `Image.WriteToFile` instead
- **`FileSystem.ExportToCSV(string filePath, object[][] data)`** node - use `CSV.WriteToFile` instead
<br>


- **`String.FromObject(object obj)`** node - use `"String from Object"` instead
<br>


- **`Excel.Read(string filePath, string sheetName)`** node - use `File.FromPath -> Excel.ReadFromFile` instead
<br>


- **All** **`PointData`** nodes
- **All** **`SurfaceData`** nodes
- **All** **`VectorData`** nodes



The following **ProtoGeometry** code that was marked as **_obsolete_** has now been removed from **LibG**
<br>


- **`IVectorEntity.AngleBetween(IVectorEntity otherVector)`** method - Use **`AngleWithVector(IVectorEntity)`**.
- **`IVectorEntity.AngleBetween(IVectorEntity otherVector, IVectorEntity rotationAxis)`** method - Use **`AngleAboutAxis(IVectorEntity, IVectorEntity)`**.

- **`ICurveEntity.PointAtDistance(double segmentLength)`** method - Use **`PointAtSegmentLength(double)`**.
- **`ICurveEntity.CoordinateSystemAtDistance(double segmentLength)`** method - Use **`CoordinateSystemAtSegmentLength(double)`**.
- **`ICurveEntity.PlaneAtDistance(double segmentLength)`** method - Use **`PlaneAtSegmentLength(double)`**.
- **`ICurveEntity.DistanceAtParameter(double param)`** method - Use **`SegmentLengthAtParameter(double)`**.
- **`ICurveEntity.ParameterAtDistance(double segmentLength)`** method - Use **`ParameterAtSegmentLength(double)`**.
- **`ICurveEntity.LengthBetweenParameters(double startParam, double endParam)`** method - Use **`SegmentLengthBetweenParameters(double, double)`**.
- **`ICurveEntity.DivideEqually(int divisions)`** method - Use **`PointsAtEqualSegmentLength(...)`** + **`SplitByPoints(...)`**.
- **`ICurveEntity.DivideByDistance(int divisions)`** method - Use **`PointsAtEqualChordLength(...)`** + **`SplitByPoints(...)`**.
- **`ICurveEntity.DivideByLengthFromParameter(double length, double parameter)`** method - Use **`PointsAtSegmentLengthFromPoint(...)`** + **`SplitByPoints(...)`**.
- **`ICurveEntity.DivideByDistanceFromParameter(double distance, double parameter)`** method - Use **`PointsAtChordLengthFromPoint(...)`** + **`SplitByPoints(...)`**.
- **`ICurveEntity.ParameterTrimStart(double startParameter)`** method - Use **`TrimByStartParameter(double)`**.
- **`ICurveEntity.ParameterTrimEnd(double endParameter)`** method - Use **`TrimByEndParameter(double)`**.
- **`ICurveEntity.ParameterTrim(double startParameter, double endParameter)`** method - Use **`TrimByParameter(double, double)`**.
- **`ICurveEntity.ParameterTrimInterior(double startParameter, double endParameter)`** method - Use **`TrimInteriorByParameter(double, double)`**.
- **`ICurveEntity.ParameterTrimSegments(double[] parameters)`** method - Use **`TrimSegmentsByParameter(double[] parameters)`**.
- **`ICurveEntity.SplitByParameter(double parameter)`** method - Use **`SplitByParameter(double[] parameters)`**.
- **`ICurveEntity.ParameterSplit(double parameter)`** method - Use **`SplitByParameter(double)`** (or **`SplitByParameter(new[] { p })`**).
- **`ICurveEntity.ParameterSplit(double[] parameters)`** method - Use **`SplitByParameter(double[] parameters)`**.
- **`ICurveEntity.Join(ICurveEntity curve)`** method - Use **`Join(ICurveEntity[] curves)`**.

- **`ISurfaceEntity.Join(ISurfaceEntity otherSurface)`** method - Use **`PolySurface.ByJoinedSurfaces(...)`**.

- **`IGeometryFactory.BoundingBoxByGeometry(IGeometryEntity geom)`** method - Use **`BoundingBox.ByGeometry(IGeometryEntity[] geom)`**.
- **`IGeometryFactory.EllipseArcByPlaneRadiiStartAngleSweepAngle(IPlaneEntity plane, double xRadius, double yRadius, double startAngle, double sweepAngle)`** method - Use **`EllipseArc.ByPlaneRadiiAngles(...)`**.
- **`IGeometryFactory.SurfaceByLoft(ICurveEntity[] crossSections, ICurveEntity guideCurve)`** method - Use **`Surface.ByLoft(ICurveEntity[] crossSections, ICurveEntity[] guideCurves)`**.
- **`IGeometryFactory.PolySurfaceBySweep(ICurveEntity rail, ICurveEntity profile)`** method - Use **`PolySurface.BySweep(ICurveEntity rail, ICurveEntity[] crossSection)`**.
- **`IGeometryFactory.TSplineSurfaceBuildPipes(ICurveEntity[] curves, double defaultRadius, double snappingTolerance, int[] segmentCounts, double[] endRotations, double[] endRadii, double[] endPercentage, bool inSmoothMode)`** method - Use **`TSplineSurfaceBuildPipes(...)`** overload with extended parameters (auto-handle start/end, start/end rotations & radii, start/end positions).

- **`ISolidEntity.UnionAll(ISolidEntity[] solids)`** method - Use **`Solid.ByUnion(...)`**.

- **`ITSplineSurfaceEntity.CreateMatch(ITSplineEdgeEntity[] tsEdges, ICurveEntity[] curves, ...)`** method - Use **`CreateMatch(...)`** overload (includes **`scale`** parameter).
- **`ITSplineSurfaceEntity.CreateMatch(ITSplineEdgeEntity[] tsEdges, IEdgeEntity[] brepEdges, ...)`** method - Use **`CreateMatch(...)`** overload (includes **`scale`** parameter).

- **`Vector.AngleBetween(Vector otherVector)`** method - Use **`AngleWithVector(Vector)`**.
- **`Vector.AngleBetween(Vector otherVector, Vector rotationAxis)`** method - Use **`AngleAboutAxis(Vector, Vector)`**.

- **`BoundingBox.ByGeometry(Geometry geom)`** method (static) - Use **`BoundingBox.ByGeometry(Geometry[] geom)`**.

- **`EllipseArc.ByPlaneRadiiStartAngleSweepAngle(Plane plane, double xRadius, double yRadius, double startAngle, double sweepAngle)`** method (static) - Use **`EllipseArc.ByPlaneRadiiAngles(...)`**.

- **`Surface.ByLoft(IEnumerable<Curve> crossSections, Curve guideCurve)`** method (static) - Use **`Surface.ByLoft(IEnumerable<Curve> crossSections, IEnumerable<Curve> guideCurves)`**.
- **`Surface.Join(Surface otherSurface)`** method - Use **`PolySurface.ByJoinedSurfaces(...)`**.

- **`Solid.ByLoft(IEnumerable<Curve> crossSections, Curve guideCurve)`** method (static) - Use **`Solid.ByLoft(IEnumerable<Curve> crossSections, IEnumerable<Curve> guideCurves)`**.
- **`Solid.UnionAll(IEnumerable<Solid> solids)`** method - Use **`Solid.ByUnion(...)`**.

- **`PolySurface.BySweep(Curve rail, Curve profile)`** method (static) - Use **`PolySurface.BySweep(Curve rail, Curve[] crossSection)`**.

- **`TSpline.TSplineSurface.BuildPipes(IEnumerable<Curve> curves, double defaultRadius, double snappingTolerance, IEnumerable<int> segmentsCount, IEnumerable<double> endRotations, IEnumerable<double> endRadii, IEnumerable<double> endPercentage, bool inSmoothMode)`** method (static) - Use **`BuildPipes(...)`** overload with extended parameters (auto-handle start/end, start/end rotations & radii, start/end positions).
- **`TSpline.TSplineSurface.CreateMatch(IEnumerable<TSplineEdge> tsEdges, IEnumerable<Curve> curves, ...)`** method - Use **`CreateMatch(...)`** overload (includes **`scale`** parameter).
- **`TSpline.TSplineSurface.CreateMatch(IEnumerable<TSplineEdge> tsEdges, IEnumerable<Edge> brepEdges, ...)`** method - Use **`CreateMatch(...)`** overload (includes **`scale`** parameter).

- **`Geometry.ExportToSAT(string filePath)`** method - Use **`ExportToSAT(IEnumerable<Geometry> geometry, string filePath)`**.
- **`Geometry.ExportToSAT(string filePath, double unitsMM)`** method - Use **`ExportToSAT`** UI node instead.
- **`Geometry.ExportToSAT(IEnumerable<Geometry> geometry, string filePath, double unitsMM)`** method (static) - Use **`ExportToSAT`** UI node instead.
- **`Geometry.SerializeAsSAB()`** method - Use **`SerializeAsSAB(IEnumerable<Geometry> geometry)`**.
