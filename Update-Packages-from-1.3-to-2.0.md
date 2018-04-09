# Custom Nodes
[Organizing Custom Nodes in librarie.js](https://github.com/DynamoDS/Dynamo/wiki/Library-2.0-Add-Ons-Organization#customnodes)

Known Issues: A coinciding custom node name and category name at the same level in librarie.js causes unexpected behavior. [QNTM-3653](https://jira.autodesk.com/browse/QNTM-3653) 

# Zero Touch Nodes

# Node Model Nodes

### Json Constructor
The most common change required for updating nodes derived from the `NodeModel` base class (or related ie `DSDropDownBase`) is the need to add a Json constructors to your class.  Your original constructor will still handle initializing a new node that is created within dynamo (via the library for example).  The Json constructor is required to initial I node that is deserialized form a saved .dyn file.   The Json constructor differs from the base constructor in that it has `PortModel` parameters for the inPorts and outPorts which are provided by the Json deserialization logic.  The user logic to register the Ports for the node is not required as the data exists in the .dyn file.  An example of the Json looks like this:


`using Newtonsoft.Json; //New dependency for Json`

………

`[JsonConstructor] //Attribute required to identity the Json constructor`

`//Minimum constructor implementation.  Note that the base method invocation must also be present.
FooNode(IEnumerable<PortModel> inPorts, IEnumerable<PortModel> outPorts) : base(inPorts, outPorts) { }` 


Any user logic which existed in the class constructor that involve initialization of specific data that is serialized into the .dyn file (for example setting Port registration, lacing strategy, etc) are not required to be repeated in this constructor.  Other user logic however must be duplicated in the Json constructor (for example, initializing event handlers for the node).

Examples can be found here in the DynamoSamples repo -> [ButtonCustomNodeModel](https://github.com/DynamoDS/DynamoSamples/blob/master/src/SampleLibraryUI/Examples/ButtonCustomNodeModel.cs#L156), [DropDown](https://github.com/DynamoDS/DynamoSamples/blob/master/src/SampleLibraryUI/Examples/DropDown.cs#L23), or [SliderCustomNodeModel](https://github.com/DynamoDS/DynamoSamples/blob/master/src/SampleLibraryUI/Examples/SliderCustomNodeModel.cs#L123)




# Package Organization