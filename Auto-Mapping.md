Before a node's evaluate method is called, each argument in the list of incoming argument is compared to the corresponding type specified on the port data object corresponding to the port. This type will be one of the Value types Number, String, Container, or List. The way in which automatic mapping of inputs is handled is based on a 


The cases are as follows:

Full Match:
All argument types match with all ports' expected types. No map is performed.

Partial Match:
Some argument types match with some ports' expected types. Map is performed.

No Match:
No argument types match with any of the ports' expected types. Map is performed. 


All argument types match expected type -> No map.
Some argument types match expected type -> Map.
No argument types match expected type -> Map.
Argument type is a list and expected type is a list -> Check whether argument is list of lists, if yes -> Map. If no -> No map. 