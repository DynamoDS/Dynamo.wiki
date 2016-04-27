It took nearly 3 years for Dynamo to get to 1.0. It would be great if it could take slightly less to get from 1.0 to 2.0. This document will track the proposed changes to this repository and to the Dynamo API to achieve Dynamo 2.0.

### Dynamo Repository

The Dynamo repository has grown to include DynamoCore, the WPF UI used in Dynamo Studio and Dynamo for Revit, and all of the node libraries shipped with those products. The focus in Dynamo 2.0 will be in making the repository slimmer, representing only Dynamo's core, and not all the bits that are parts of Dynamo-based applications. The Dynamo NuGet packages will be the primary mechanism by which associated projects consume the Dynamo APIs.

- Remove all node library projects from `Dynamo.All.sln`. 
- Move all node libraries to package-formatted repositories. Each node library currently residing in core should be moved, along with its testing libraries to individual repositories which are formatted as packages.
- Enable automated build and testing of all node library repositories.
- A Readme and Documentation for all node libraries should be provided in a consistent manner. For documentation, consider using the same framework in place to generate the documentation for the core API.
- Move the `DynamoManipulation` extension to a separate repository.
- Move the `DynamoPackages` extension to a separate repository.
- Move `DynamoSandbox` and `DynamoCoreWpf` to a separate repository.
- Move the `UpdateManager` to a separate assembly, `UpdateManager.dll`
- Move all issues associated with specific node libraries or Dynamo for Revit to their respective repositories.

### Dynamo API
- Create automatic builds of Dynamo NuGets during build.
- Remove all build errors in `Dynamo.All.sln`
- Remove all `InternalsVisibleTo` except for testing projects from `DynamoCore`.

#### Interfaces
- Rename `DynamoCore` to `Dynamo`
- Create `Dynamo.Interfaces` assembly. Move interfaces for the model here. Reference `Dynamo.Interfaces` in `Dynamo`
  - `IDynamo`
  - `INode`
  - `IWorkspace`
  - `IConnector`
  - `IGroup` 
  - `INote`
- Replace all references to `DynamoCore` types with references to their interface.

