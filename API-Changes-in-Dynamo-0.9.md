## Dynamo Core
- All node attributes, `NodeNameAttribute`, `NodeCategoryAttribute`, `NodeSearchTagAttribute`..., have been moved from the `Dynamo.Models` namespace to the `Dynamo.Nodes` namespace. *This namespace will change again in the next release.*

## Python
  - `DSIronPythonNode.PythonNodeBase` is now `PythonNodeModels.PythonNodeBase`
  - `DSIronPythonNode.PythonNode` is now `PythonNodeModels.PythonNode`
  - `DSIronPythonNode.PythonStringNode` is now `PythonNodeModels.PythonStringNode`.
  - `DSIronPythonNode.PythonNodeViewCustomization` is now `PythonNodeModelsWpf.PythonNodeViewCustomization`
  - `DSIronPythonNode.ScriptEditorWindow` is now `PythonNodeModelsWpf.ScriptEditorWindow`