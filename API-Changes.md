This document details changes to the Dynamo API.

### 0.9.0 ###
- All node attributes, `NodeNameAttribute`, `NodeCategoryAttribute`, `NodeSearchTagAttribute`..., have been moved from the `Dynamo.Models` namespace to the `Dynamo.Nodes` namespace. *This namespace will change again in the next release.*

### 0.9.1 ###
- The `Dynamo.Rendering` namespace has been renamed to `Dynamo.Visualization`.
- `Dynamo.Configuration`
  - `Dynamo.UI.Configurations` is now `Dynamo.Configuration.Configurations`
  - `Dynamo.Core.PathManagerParams` is now `Dynamo.Configuration.PathManagerParams`
  - `Dynamo.Core.PathManager` is now `Dynamo.Configuration.PathManager`
  - `Dynamo.Interfaces.IPathResolver` is now `Dynamo.Configuration.IPathResolver`
  - `Dynamo.Interfaces.IPathManager` is now `Dynamo.Configuration.IPathManager`
  - `Dynamo.Interfaces.IPreferences` is now `Dynamo.Configuration.IPreferences`
  - `Dynamo.PreferenceSettings` is now `Dynamo.Configuration.PreferenceSettings`