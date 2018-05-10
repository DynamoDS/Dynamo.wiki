

# Updating your packages and Dynamo libraries for Dynamo 2.x.
# Introduction:


Dynamo 2.0 has recently been released. 2.0 is a major release and some APIs have been changed or removed. One of the largest changes that will effect node and package authors is our move to a json file format.

In general Zero Touch node authors will have little to no work to do to get their packages running in 2.0.

UI nodes and nodes that derive directly from NodeModel will take more work to get running in 2.x.

Extension authors may also have some potential changes to make - depending on how much of the Dynamo core APIs they use in their extensions.

## General packaging rules:
* do not bundle dynamo or dynamo revit .dlls with your package. These dlls will already be loaded by dynamo. If you bundle a different version than the user has loaded *(ie you distribute dynamo core 1.3 but the user is running your package on dynamo 2.0)* mysterious runtime bugs will occur. This includes dlls like `DynamoCore.dll`, `DynamoServices.dll`, `DSCodeNodes.dll`, `ProtoGeometry.dll` 

* do not bundle and distribute `newtonsoft.json.net` with your package if you can avoid it. This dll will also be loaded by dynamo 2.x already. The same issue as above can occur.

* do not bundle and distribute `CEFSharp` with your package if you can avoid it. This dll will also be loaded by dynamo 2.x already. The same issue as above can occur.

* In general avoid sharing dependencies with dynamo or revit if you need to control the version of that dependency.

## Common Issues:
___
1. upon opening a graph some nodes have multiple ports with the same name, but the graph looked fine when saving. This issue can have a few causes.

    The common root cause is that for some reason the node was created using a constructor that recreated the ports. - This applies to NodeModel UI nodes. Instead a constructor which loaded the ports should have been used. These constructors are usually marked `[JsonConstructor]` *see below for examples*

![](https://discourse-cdn-sjc1.com/business6/uploads/dynamobim/original/3X/d/c/dc450b2a6e2d55f76903f40ce30f986b642124ab.png)



This can occur because:
*  there was simply no matching `[JsonConstructor]`, or it was not passed the `Inports` and `Outports` from the json .dyn.

* There were two versions of Json.net loaded into the same process at the same time causing .net runtime failure so that the `[JsonConstructor]` attribute could not be used correctly to mark the constructor.

* dynamoServices.dll with a different version than the current dynamo version has been bundled with the package and is causing the .net runtime to fail to identify the `[MultiReturn]` attribute so zero touch nodes marked with various attributes will fail to have them applied. You might find that a node returns a single dictionary output instead of multiple ports.

___
2. Nodes are completely missing upon loading the graph with some errors in the console.

* This might occur if your deserialization failed for some reason. It's good practice to serialize only properties you need. We can use `[JsonIgnore]` on complex properties you don't need to load or save to ignore them. Properties like a `function pointer, delegate, action, ` or  `event` etc. These should not be serialized as they will usually fail to deserialize and cause a runtime error.


# Upgrading In Depth:

## Custom Nodes 1.3 - > 2.0
[Organizing Custom Nodes in librarie.js](https://github.com/DynamoDS/Dynamo/wiki/Library-2.0-Add-Ons-Organization#customnodes)

Known Issues: 

* A coinciding custom node name and category name at the same level in librarie.js causes unexpected behavior. [QNTM-3653](https://jira.autodesk.com/browse/QNTM-3653) - avoid using the same names for category and nodes.

* Comments will be turned into block comments instead of line comments.

* short type names will be replaced with full names. For example if you did not specify a type when you load the custom node again you will see `var[]..[]` - as this is the default type.
___
## Zero Touch Nodes 1.3 -> 2.0
* In Dynamo 2.0 List and Dictionary types have been split and the syntax for creating Lists and Dictionaries has been changed. Lists are initialized using `[]` while dictionaries use `{}`.
If you were previously using the `DefaultArgument` attribute to mark parameters on your zero touch nodes and used list syntax to default to a specific list like `someFunc([DefaultArgument("{0,1,2}")])` - this will no longer be valid, and you will need to modify the designscript snippet to use the new initialization syntax for lists.

* As noted above do not distribute dynamo dlls with your packages. (`DynamoCore`, `DynamoServices` etc).
___

## Node Model Nodes 1.3 -> 2.0

Node Model nodes require the most work to update to Dynamo 2.x. At a high level you will need to implement constructors that will only be used for loading your nodes from json in addition to the regular nodeModel constructors that are used for instantiating new instances of your node types. To differentiate between these you mark the load time constructors with `[JsonConstructor]` which is an attribute from newtonsoft.Json.net.

The names of the parameters in the constructor should generally match the names of the json properties - though this mapping gets more complicated if you override the names that are serialized using [JsonProperty] attributes. 
[See the Json.net documentation for more information.](https://www.newtonsoft.com/json/help/html/Introduction.htm)
___
### Json Constructors
The most common change required for updating nodes derived from the `NodeModel` base class (or other dynamo core base classes, ie `DSDropDownBase`) is the need to add a Json constructor to your class.

Your original parameter-less constructor will still handle initializing a new node that is created within dynamo (via the library for example).  The Json constructor is required to initialize a node that is deserialized *(loaded)* from a saved .dyn or .dyf file.

The Json constructor differs from the base constructor in that it has `PortModel` parameters for the `inPorts` and `outPorts`, which are provided by the Json loading logic. The call to register the ports for the node are not required here, as the data exists in the .dyn file.  An example of a Json constructor looks like this:


`using Newtonsoft.Json; //New dependency for Json`

………

`[JsonConstructor] //Attribute required to identity the Json constructor`

`//Minimum constructor implementation.  Note that the base method invocation must also be present.`

`FooNode(IEnumerable<PortModel> inPorts, IEnumerable<PortModel> outPorts) : base(inPorts, outPorts) { }` 

This syntax `:base(Inports,outPorts){}` calls the base `nodeModel` constructor and passes the deserialized ports to it.


Any special logic that existed in the class constructor that involves initialization of specific data that is serialized into the .dyn file *(for example setting Port registration, lacing strategy, etc)* are not required to be repeated in this constructor as these values can be read from the json.

This is the major difference between the Json constructor and non Json constructors for your nodeModels. Json constructors are invoked when loading from a file and are passed loaded data.  Other user logic however must be duplicated in the Json constructor *(for example, initializing event handlers for the node or attaching)*.


Examples can be found here in the DynamoSamples repo -> [ButtonCustomNodeModel](https://github.com/DynamoDS/DynamoSamples/blob/master/src/SampleLibraryUI/Examples/ButtonCustomNodeModel.cs#L156), [DropDown](https://github.com/DynamoDS/DynamoSamples/blob/master/src/SampleLibraryUI/Examples/DropDown.cs#L23), or [SliderCustomNodeModel](https://github.com/DynamoDS/DynamoSamples/blob/master/src/SampleLibraryUI/Examples/SliderCustomNodeModel.cs#L123)

___
### Public Properties and Serialization

Previously a developer could serialize and deserialize specific model data to the xml document via the `SerializeCore` and `DeserializeCore` methods.  These methods still exist in the API but will be deprecated in a future release of Dynamo (an example can be found [here](https://github.com/DynamoDS/Dynamo/blob/master/src/Libraries/CoreNodeModels/Input/DoubleSlider.cs#L140)). With the Json.NET implementation now `public` properties on the NodeModel derived class can be serialized to the .Dyn file directly.  Json.Net provide multiple attributes to control how the property is serialized.

This example which specifies a `PropertyName` is found [here](https://github.com/DynamoDS/Dynamo/blob/master/src/Libraries/CoreNodeModels/Input/ColorPalette.cs#L38) in the Dynamo repo.

`[JsonProperty(PropertyName = "InputValue")]`

`public DSColor DsColor {...`
___
### Converters:

 **Note** 
 If you make your own json.net converter class, dynamo does not currently have a mechanism to let you inject it into the load and save calls and so even if you mark your clas with the `[JsonConverter]` attribute it may not be used - instead you can call your converter directly in your setter or getter. *//TODO need confirmation of this limitation. Any evidence is welcome.*

An example that specifies a serialization method to convert the property to a string is found [here](https://github.com/DynamoDS/Dynamo/blob/master/src/Libraries/CoreNodeModels/DynamoConvert.cs#L66) in the Dynamo repo.

`[JsonProperty("MeasurementType"), JsonConverter(typeof(StringEnumConverter))]`
        
`public ConversionMetricUnit SelectedMetricConversion{...`

___
### Ignoring Properties 

Finally `public` properties that are not meant for serialization need to have the `[JsonIgnore]` attribute added.  When the nodes is saved to the Dyn file this insures this data is ignored by the serialization mechanism and will not cause unexpected consequences when the graph is opened again.  An example of this can be [here](https://github.com/DynamoDS/Dynamo/blob/master/src/Libraries/CoreNodeModels/DynamoConvert.cs#L45) in the Dynamo repo.

___
### Undo/Redo
As mentioned above `SerializeCore` and `DeserializeCore` methods were used in the past to save and load nodes into the xml .dyn file. In addition they were also used to save and load the node state for undo/redo and **still are!** If you wish to implement complex undo/redo functionality for your nodeModel UI node then you will need to implement these methods and serialize into the xml document object provided as a parameter to these methods. This should be a rare use case except for complex UI nodes.

___
### Input and Output Port APIs

One common occurrence in NodeModel nodes affected by 2.0 API changes is port registration in the node constructor.  Looking at examples in the Dynamo or DynamoSamples repo you previously will have found use of the `InPortData.Add()` or `OutPortData.Add()` methods.  Previously in the Dynamo API the `InPortData` and `OutPortData` public properties were marked as deprecated.  In 2.0 these properties have been removed.  Developers should now use `InPorts.Add()` and `OutPorts.Add()` methods.  Additionally these two `Add()` methods have slightly different signatures:

`InPortData.Add(new PortData("Port Name", "Port Description")); //Old version valid in 1.3 but now deprecated`

vs

`InPorts.Add(new PortModel(PortType.Input, this, new PortData("Port Name", "Port Description"))); //Recommended 2.0` 

Examples of converted code can be found here in the Dynamo Repo -> [DynamoConvert.cs](https://github.com/DynamoDS/Dynamo/blob/RC2.0.0_master/src/Libraries/CoreNodeModels/DynamoConvert.cs#L142), or [FileSystem.cs](https://github.com/DynamoDS/Dynamo/blob/RC2.0.0_master/src/Libraries/CoreNodeModels/Input/FileSystem.cs#L281)


The other common use case that is affected by the 2.0 API changes relates to the methods commonly used in the `BuildAst()` method to determine node behavior based on the presence or absence of port connectors.  Previously `HasConnectedInput(index)` was used to validate a connected port state.  Developers should now use the `InPorts[0].IsConnected` property to check the port connection state.  An example of the this con be found in [ColorRange.cs](https://github.com/DynamoDS/Dynamo/blob/RC2.0.0_master/src/Libraries/CoreNodeModels/ColorRange.cs#L83) in the Dynamo Repo.

___
## Examples:
Let's walk through upgrading a 1.3 UI node to Dynamo 2.x.

``` c#
using System;
using System.Collections.Generic;
using Dynamo.Graph.Nodes;
using CustomNodeModel.CustomNodeModelFunction;
using ProtoCore.AST.AssociativeAST;
using Autodesk.DesignScript.Geometry;

namespace CustomNodeModel.CustomNodeModel
{
    [NodeName("RectangularGrid")]
    [NodeDescription("An example NodeModel node that creates a rectangular grid. The slider randomly scales the cells.")]
    [NodeCategory("CustomNodeModel")]
    [InPortNames("xCount", "yCount")]
    [InPortTypes("double", "double")]
    [InPortDescriptions("Number of cells in the X direction", "Number of cells in the Y direction")]
    [OutPortNames("Rectangles")]
    [OutPortTypes("Autodesk.DesignScript.Geometry.Rectangle[]")]
    [OutPortDescriptions("A list of rectangles")]
    [IsDesignScriptCompatible]
    public class GridNodeModel : NodeModel
    {
        private double _sliderValue;
        public double SliderValue
        {
            get { return _sliderValue; }
            set
            {
                _sliderValue = value;
                RaisePropertyChanged("SliderValue");
                OnNodeModified(false);
            }
        }
        public GridNodeModel()
        {
            RegisterAllPorts();
        }
        public override IEnumerable<AssociativeNode> BuildOutputAst(List<AssociativeNode> inputAstNodes)
        {
            if (!HasConnectedInput(0) || !HasConnectedInput(1))
            {
                return new[] { AstFactory.BuildAssignment(GetAstIdentifierForOutputIndex(0), AstFactory.BuildNullNode()) };
            }
            var sliderValue = AstFactory.BuildDoubleNode(SliderValue);
            var functionCall =
              AstFactory.BuildFunctionCall(
                new Func<int, int, double, List<Rectangle>>(GridFunction.RectangularGrid),
                new List<AssociativeNode> { inputAstNodes[0], inputAstNodes[1], sliderValue });

            return new[] { AstFactory.BuildAssignment(GetAstIdentifierForOutputIndex(0), functionCall) };
        }
    }
}

```

All we need to do to this `nodeModel` class to get it loading and saving correctly in 2.0 is add a jsonConstructor to handle loading of the ports. We simply pass the ports on the base constructor and this implementation is empty.

``` c#
[JsonConstructor]
protected GridNodeModel(IEnumerable<PortModel> Inports, IEnumerable<PortModel> Outports ) :
base(Inports,Outports)
{

}
```

Note: Do not call `RegisterPorts()` or some variation of that in your JsonConstructor - this will cause the input and output parameter attributes on your node class:
```  
[InPortNames("xCount", "yCount")]
[InPortTypes("double", "double")] 
```
to be used to construct new ports! **We don't want this**, since we want to use the loaded ports which are passed to your constructor.

This example adds the minimal loading json constructor possible. But what if we need to do some more complex construction logic, like setup some listeners for event handling inside the constructor. The next sample does this and is taken from the 
[DynamoSamples Repo](https://github.com/DynamoDS/DynamoSamples)
 and is linked above in the `JsonConstructors Section` of this document.

 here is a constructor for a UI node that has a more complex constructor:
 
 ``` c#
 public ButtonCustomNodeModel()
        {
            // When you create a UI node, you need to do the
            // work of setting up the ports yourself. To do this,
            // you can populate the InPorts and the OutPorts
            // collections with PortData objects describing your ports.
            InPorts.Add(new PortModel(PortType.Input, this, new PortData("inputString", "a string value displayed on our button")));

            // Nodes can have an arbitrary number of inputs and outputs.
            // If you want more ports, just create more PortData objects.
            OutPorts.Add(new PortModel(PortType.Output, this, new PortData("button value", "returns the string value displayed on our button")));
            OutPorts.Add(new PortModel(PortType.Output, this, new PortData("window value", "returns the string value displayed in our window when button is pressed")));

            // This call is required to ensure that your ports are
            // properly created.
            RegisterAllPorts();

            // Listen for input port disconnection to trigger button UI update
            this.PortDisconnected += ButtonCustomNodeModel_PortDisconnected;

            // The arugment lacing is the way in which Dynamo handles
            // inputs of lists. If you don't want your node to
            // support argument lacing, you can set this to LacingStrategy.Disabled.
            ArgumentLacing = LacingStrategy.Disabled;

            // We create a DelegateCommand object which will be 
            // bound to our button in our custom UI. Clicking the button 
            // will call the ShowMessage method.
            ButtonCommand = new DelegateCommand(ShowMessage, CanShowMessage);

            // Setting our property here will trigger a 
            // property change notification and the UI 
            // will be updated to reflect the new value.
            ButtonText = defaultButtonText;
            WindowText = defaultWindowText;
        }
```

when we add a json constructor for this node for loading this node from a file we have to recreate some of this logic, but note that we do not include the code that creates ports, sets lacing, or sets the default values for properties which we can load from the file.

``` c#

        // This constructor is called when opening a Json graph.

        [JsonConstructor]
        ButtonCustomNodeModel(IEnumerable<PortModel> inPorts, IEnumerable<PortModel> outPorts) : base(inPorts, outPorts)
        {
            this.PortDisconnected += ButtonCustomNodeModel_PortDisconnected;
            ButtonCommand = new DelegateCommand(ShowMessage, CanShowMessage);
        }
```

note that other public properties that were serialized into the json like `ButtonText` and `WindowText` did not to be added as explicit parameters to the constructor - they are set automatically by Json.net using the setters for those properties.
