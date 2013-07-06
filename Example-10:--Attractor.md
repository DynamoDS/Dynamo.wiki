
Example 05:  Attractors

This exercise will guide the user through a simple computational design problem using Dynamo.  The user will construct an “attractor” logic wherein the distance between points will be used to drive a geometric variation.  
*	Learn how to compute relationships between XYZ geometry.
*	Learn how to construct a basic mathematical relationship with Dynamo Nodes.
*	Learn how to create variations in geometry with distance-driven values. 
*	Convert abstract Geometry to Model Lines
*	Visualize geometry in a number of ways

This example creates Revit elements that can be made in any environment, so you can work in any Revit or Vasari context.

1.	Open Attractor Logic_start.dyn, Set to Run Automatically, and Run
2.	Zoom to Fit Watch 3d   
3.	Adjust the slider wired into the Circle generating component. Notice that although you are getting different sized circles, you are not creating Revit geometry. 
4.	Adjust the Sliders for the ‘Attractor” Point.  Notice that there is no geometric representation although the Watch node registers a change  
5.	In the View menu, click on Preview Background.  All geometric entities are rendered in the canvas.
a.	Toggle Navigation by clicking cntrl-G.  Zoom out with the scroll wheel, orbit with right click, and pan with middle mouse
b.	Hit cntrl-G to exit navigation
c.	Change the Attractor Point sliders, see XYZ and Circles in the same view.
6.	Now we need to connect the proximity of the Attractor Point to the radius of the circles.  In the lower portion of the screen, find a cluster of nodes:  XYZ Distance, Divide, and a Number.
7.	Measure the distance between each grid point and the attractor point.  Pass the position of the Attractor point and the position of each XYZ Point grid to the XYZ Distance node and then connect the resulting distance to the circle’s radius.   
8.	The resulting Geometry is a bit of a mess, as each circle has the same radius as the distance of the attractor point.  Let’s moderate this by passing the XYZ Distance Node through a Divivision operator first
9.	So far we have just made abstract geometry.  We can dump out this data into Revit Model Lines by attaching the Circle or Watch 3d outputs to Reference Curve and New Sketch Plane nodes
10.	The resulting workflow results in this Revit Geometry which is still associated with the graph. 
a.	 Experiment with the sliders to get a feel for changes in model update with and without Revit geometry.  
b.	If you save the Dynamo file and the Vasari file, the Dynamo file will “remember” the geometry it has previously created and manipulate its parameters later, not create new stuff.
  
