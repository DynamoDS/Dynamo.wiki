Availability of a DesignScript node in Dynamo requires building off of the designscript-node branch. Information on how to build the DesignScript branch can be found [here](https://github.com/ikeough/Dynamo/wiki/Building-the-DesignScript-branch).


This node allows the execution of DesignScript scripts inside of Dynamo. The DesignScript website, [designscript.org](http://designscript.org), contains both [introductory manuals](http://designscript.org/manual) and [tutorial videos](http://designscript.org/videos). 

The node accepts either a single object or a list of objects in the "IN" parameter. These objects are available in the script via the `IN` variable, eg:

```value = IN;```

or

```
x_val = IN[0];
y_val = IN[1];
z_val = IN[2];
```


