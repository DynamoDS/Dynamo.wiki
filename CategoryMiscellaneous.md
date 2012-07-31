##Apply
###Description
Applies arguments to a function

###Inputs
  * **func** (*object*) - Procedure

###Output
  * **result** (*object*) - Result


##Arduino
###Description
An element which allows you to read from an Arduino microcontroller.



###Output
  * **output** (*double*) - Serial output


##Debug Breakpoint
###Description
Halts execution until user clicks button.

###Inputs
  * **** (*object*) - Object to inspect

###Output
  * **** (*object*) - Object inspected


##Identity
###Description
Identity function

###Inputs
  * **x** (*bool*) - in

###Output
  * **x** (*object*) - out


##Perform All
###Description
Executes expressions in a sequence



###Output
  * **last** (*object*) - Result of final expression


##Python Script
###Description
Runs an embedded IronPython script

###Inputs
  * **IN** (*object*) - Input

###Output
  * **OUT** (*object*) - Result of the python script


##Read File
###Description
Create an element for reading and watching data in a file on disk.

###Inputs
  * **path** (*string*) - Path to the file

###Output
  * **contents** (*string*) - File contents


##Reset File Watcher
###Description
Resets state of FileWatcher so that it watches again.



###Output
  * **fw** (*FileWatcher*) - Updated watcher.


##Wait for Change
###Description
Waits for the specified watched file to change.



###Output
  * **changed?** (*bool*) - True: File was changed. False: Timed out.


##Watch
###Description
Visualize the output of node.



###Output
  * **** (*string*) - Watch contents.


##Watch File
###Description
Create an element for reading and watching data in a file on disk.



###Output
  * **fw** (*FileWatcher*) - Instance of a FileWatcher.


##Watched File Changed?
###Description
Checks if the file watched by the given FileWatcher has changed.



###Output
  * **changed?** (*bool*) - Whether or not the file has been changed.


##Web Request
###Description
An element which gathers data from the web using a URL.



###Output
  * None
