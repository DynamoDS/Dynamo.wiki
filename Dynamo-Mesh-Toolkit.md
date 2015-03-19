

## Introduction

The Dynamo Mesh Toolkit is available through the Dynamo package manager. To install, select "Search for a Package" from the Packages menu, and search for MeshToolkit. Click the down arrow in a circle icon on the left hand side of the window to install. After installation, you will have a MeshToolkit node group in the Library pane on the left side of Dynamo.

The Dynamo Mesh Toolkit provides tools to import meshes from external file formats, create a mesh from Dynamo geometry objects, and manually build meshes by their vertices and indices. The library also provides tools to modify meshes, repair meshes, or extract horizontal slices for use in fabrication.

The Dynamo Mesh Toolkit is part of Autodesk's ongoing mesh research, and as such will continue to grow over the coming years. Expect new methods to appear on the toolkit frequently, and feel free to reach out to the Dynamo team with

## Nodes

### Constructors

#### ImportFile
![](https://lh6.googleusercontent.com/YLu8CK0hG9e0hUvrHkY8EeUHQ--Na4lQVMRc7YwNDgOeVuP6A0x6DNlUW6BlhAE1fCbcPZ-VbIwjhgI=w2560-h1294)

* ByGeometry
* ByVerticesAndIndices

### Query Methods
* VertexCount
* EdgeCount
* TriangleCount
* Vertices
* Edges
* Triangles

### Other Methods
* Repair
* CloseCracks
* MakeWatertight
* ExportMeshes
* Intersect

### Transformation Methods

## Examples