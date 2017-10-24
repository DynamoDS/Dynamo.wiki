A NodeModel Node is a user defined node inheritted from `NodeModel` class inside Dynamo. Usually you want to make this kind of node when you want to customize UI, Lacing or interact with the graph from your node.

An example of NodeModel Node would be [Range Node](https://github.com/DynamoDS/Dynamo/blob/master/src/Libraries/CoreNodeModels/Range.cs):
``` c#
public class Range : NodeModel
```

Starting from Dynamo 2.0 which transit from XML Dyn to Json Dyn file format, you will need a Json Constructor for your node so opening a file containing your node will work.
A regular constructor looks like this:
``` c#
        /// <summary>
        /// Default constructor for Range Node
        /// </summary>
        public Range()
        {
            // Adding defaults ports and default values for ports
            InPorts.Add(new PortModel(PortType.Input, this, new PortData("start", Resources.RangePortDataStartToolTip, startPortDefaultValue)));
            InPorts.Add(new PortModel(PortType.Input, this, new PortData("end", Resources.RangePortDataEndToolTip, endPortDefaultValue)));
            InPorts.Add(new PortModel(PortType.Input, this, new PortData("step", Resources.RangePortDataStepToolTip, stepPortDefaultValue)));
            OutPorts.Add(new PortModel(PortType.Output, this, new PortData("seq", Resources.RangePortDataSeqToolTip)));

            RegisterAllPorts();

            ArgumentLacing = LacingStrategy.Auto;
        }
```
The complexity of json contructor will be depending on if you are going to add default values for ports.

If you are, you will need to set PortModel.DefaultValue in the Json contructor because the order of how chained constructors are call. 
``` c#
        /// <summary>
        /// Json Constructor for Range Node
        /// </summary>
        /// <param name="inPorts"></param>
        /// <param name="outPorts"></param>
        [JsonConstructor]
        private Range(IEnumerable<PortModel> inPorts, IEnumerable<PortModel> outPorts) : base(inPorts, outPorts)
        {
            if (inPorts.Count() == 3)
            {
                inPorts.ElementAt(0).DefaultValue = startPortDefaultValue;
                inPorts.ElementAt(1).DefaultValue = endPortDefaultValue;
                inPorts.ElementAt(2).DefaultValue = stepPortDefaultValue;
            }
            else
            {
                // If information from json does not look correct, clear the default ports and add ones with default value
                InPorts.Clear();
                InPorts.Add(new PortModel(PortType.Input, this, new PortData("start", Resources.RangePortDataStartToolTip, startPortDefaultValue)));
                InPorts.Add(new PortModel(PortType.Input, this, new PortData("end", Resources.RangePortDataEndToolTip, endPortDefaultValue)));
                InPorts.Add(new PortModel(PortType.Input, this, new PortData("step", Resources.RangePortDataStepToolTip, stepPortDefaultValue)));
            }
            if(outPorts.Count() == 0) OutPorts.Add(new PortModel(PortType.Output, this, new PortData("seq", Resources.RangePortDataSeqToolTip)));
            ArgumentLacing = LacingStrategy.Auto;
            SetNodeStateBasedOnConnectionAndDefaults();
        }
```

On the other hand, if your Node does not require default values, the json constructor can be as simple as the default constructor adding inPortModels and outPortModels with a JsonConstuctorAttribute `[JsonConstructor]`.
``` c#
[JsonConstructor]
        protected ScopedNodeModel(IEnumerable<PortModel> inPorts, IEnumerable<PortModel> outPorts) : base(inPorts, outPorts) { }
```