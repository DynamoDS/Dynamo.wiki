**Goal**: Take the tedium out of placing a bunch of families and numbering them to keep track of them. Leverage the increment to transform each instance.  

[![Ex11-1.png](http://buildz.info/downloads/wikiHelp/Ex11-1-75391.png)](http://buildz.info/downloads/wikiHelp/Ex11-1-75391.png "Ex11-1.png")

1.    From Vasari, Click  ![](http://buildz.info/downloads/wikiHelp/V-75390.png)   (Open).    

2.    Navigate to  **your install directory\samples\11 Indexed Family Instances\**

3.    Open **testRevitatorIncrement.rfa** from the **samples\11 Indexed Family Instances\ **directory

4.    Go to Add-ins tab and launch Dynamo (re-launch it if you already had it open)

5.    From the Dynamo File Menu, go to **Help/Samples/** **11 Indexed Family Instances\ Indexed Family Instances. **

![](http://buildz.info/downloads/wikiHelp/Ex11-2-75392.png)

6.    You should see this workspace appear: 

[![Ex11-3.png](http://buildz.info/downloads/wikiHelp/Ex11-3-75393.png)](http://buildz.info/downloads/wikiHelp/Ex11-3-75393.png "Ex11-3.png")

7.    Press Run. You should see a set of be plotted in a spiral pattern. These are family instances that are being placed by Dynamo.

8.    The **Family Type Selector** sets which family is being placed

9.    The **Family Instance Creator  - Indexed** node is a user-created node to set certain instance parameters. The main one we are interested in is named ‘**increment’ **

10.  The **Number Sequence** node creates a list from start to end at a step increment

11.  The **Map** node runs the **Family Instance Creator  - Indexed** node iteratively, placing a new family instance for each value created in the list from the **Number Sequence** node. This is what lays out the new family instances

[![Ex11-4.png](http://buildz.info/downloads/wikiHelp/Ex11-4-75394.png)](http://buildz.info/downloads/wikiHelp/Ex11-4-75394.png "Ex11-4.png")

12.  If you double click on the **Family Instance Creator  - Indexed** node we can see what makes up that definition.

13.  The main node is the actual **Family Instance Creator**, but then notice we use the **Set Instance****Parameter** node after that to set the increment value to the value of Index (the passed in variable)

14.  Another **Set Instance****Parameter** node is used to set the instance param names ‘Offset’ to always be zero.

15.  The transaction node at the right ensures a family instance is created after each pass through the loop and is updated on the screen.

<div id="section_1"><span id="More_Resources"></span>

#### More Resources

Also see [this post](http://revitator.blogspot.co.uk/2012/10/dynamo-indexed-family-instances.html "http://revitator.blogspot.co.uk/2012/10/dynamo-indexed-family-instances.html") at David Wood's blog [Revitator](http://revitator.blogspot.co.uk/ "http://revitator.blogspot.co.uk/"). 