Auto-mapping is the process by which inputs to a node are passed directly into the node's evaluate method or treated as 

Before a node's evaluate method is called, each argument in the list of incoming argument is compared to the corresponding type specified on the port data object corresponding to the port. This type will be one of the Value types Number, String, Container, or List. The way in which automatic mapping of inputs is handled is based on a 

The cases are as follows:

### Full Match:
All argument types match with all ports' expected types.   
**Mapping Behavior:**  
No map is performed.  
**Output:**   
A single or list type as output by the node's evaluate method.

### Partial Match:
Some argument types match with some ports' expected types.  
**Mapping Behavior:**  
Map is performed.  
**Output:**  
A list whose length is determined by the lacing strategy and contains multiple outputs from the node's evaluate method.

### No Match:
No argument types match with any of the ports' expected types.   
**Mapping Behavior:**  
Map is performed.  
**Output:**  
A list whose length is determined by the lacing strategy and contains multiple outputs from the node's evaluate method.

### Partial Match With Invalidation:
At least one argument is a list and the expected type is a list.  
**Mapping Behavior:**  
In this case, an additional operation is performed to determine if the argument is a list of lists. If it is, then a map is performed. If it is not, no map is performed. An example of this would be a node which expects a list, like a curve from points. If we only tested for a match between the argument and port type, we would see a match because they both specify a list. If the argument is a list of lists, we proceed with mapping with the assumption that each sublist in the list will be a suitable input for the port.  
**Output:**  
If map is performed, then this will return a list whose length is determined by the lacing strategy and contains multiple outputs from the node's evaluate method. Otherwise, this will return a single or list type as output by the node's evaluate method.

![alt text](images/mapping.png)