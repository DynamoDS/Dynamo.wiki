Availability of a DesignScript node in Dynamo requires building off of the designscript-node branch. Information on how to build the DesignScript branch can be found [here](https://github.com/ikeough/Dynamo/wiki/Building-the-designscript-node-branch).

This node allows the execution of DesignScript scripts inside of Dynamo. The DesignScript website, [designscript.org](http://designscript.org), contains both [introductory manuals](http://designscript.org/manual) and [tutorial videos](http://designscript.org/videos) on the language. 

The node accepts either a single object or a list of objects in the IN input parameter. These objects are available in the script via the `IN` global variable, eg:

`value = IN;`

or

```C
width = IN[0];
length = IN[1];
height = IN[2];
```

![Dynamo Inputs](http://designscript.org/dynamo/inputs.png)

The node outputs a list of objects specified in the script. To output objects, the following must appear in your script:
`import("DynamoOutput.dll");`

DesignScript objects are outputted with the the `OUT.Add(...)` syntax, eg:

```C
import("ProtoGeometry.dll");
import("DynamoOutput.dll");
// ... 
// ...
my_number = 1.235;
OUT.Add(my_number);
```