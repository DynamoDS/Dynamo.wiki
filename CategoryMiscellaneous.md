##Apply
###Description
Applies arguments to a function

###Inputs
  * **func** *(object)* - Procedure

###Output
  * **result** *(object)* - Result


##Arduino
###Description
Reads values from an Arduino microcontroller.

###Inputs
  * **exec** *(object)* - Execution Interval

###Output
  * **output** *(double)* - Serial output


##Concatenate Strings
###Description
Concatenates two or more strings

###Inputs
  * **s1** *(object)* - First string
  * **s2** *(object)* - Second string

###Output
  * **combined** *(object)* - Combined lists


##Create Particle System
###Description
A node which allows you to drive the position of elmenets via a particle system .



###Output
  * **ps** *(ParticleSystem)* - Particle System


##Debug Breakpoint
###Description
Halts execution until user clicks button.

###Inputs
  * **** *(object)* - Object to inspect

###Output
  * **** *(object)* - Object inspected


##Dynamic Relaxation Step
###Description
Performs a step in the dynamic relaxation simulation for a particle system.

###Inputs
  * **ps** *(ParticleSystem)* - Particle System to simulate

###Output
  * **** *(bool)* - Success?


##Evaluate Normal
###Description
Evaluate a point on a face to find the normal.



###Output
  * **XYZ** *(string)* - The normal.


##Evaluate XYZ
###Description
Evaluate a point on a face to find the XYZ location.



###Output
  * **XYZ** *(string)* - The location.


##Execution Interval
###Description
Forces an Execution after every interval

###Inputs
  * **ms** *(double)* - Delay in milliseconds

###Output
  * **** *(bool)* - Success?


##Identity
###Description
Identity function

###Inputs
  * **x** *(bool)* - in

###Output
  * **x** *(object)* - out


##Join Strings
###Description
Joins the given list of strings around the given delimiter.

###Inputs
  * **del** *(string)* - Delimier

###Output
  * **str** *(string)* - Joined string


##Number -> String
###Description
Converts a number to a string

###Inputs
  * **n** *(double)* - A number

###Output
  * **s** *(string)* - A string


##Pause
###Description
Pauses execution for a given amount of time.

###Inputs
  * **ms** *(double)* - Delay in milliseconds

###Output
  * **** *(bool)* - Success


##Perform All
###Description
Executes expressions in a sequence



###Output
  * **last** *(object)* - Result of final expression


##Python Script
###Description
Runs an embedded IronPython script

###Inputs
  * **IN** *(object)* - Input

###Output
  * **OUT** *(object)* - Result of the python script


##Python Script From String
###Description
Runs a IronPython script from a string

###Inputs
  * **script** *(string)* - Script to run
  * **IN** *(object)* - Input

###Output
  * **OUT** *(object)* - Result of the python script


##Read File
###Description
Reads data from a file.

###Inputs
  * **path** *(string)* - Path to the file

###Output
  * **contents** *(string)* - File contents


##Reset File Watcher
###Description
Resets state of FileWatcher so that it watches again.



###Output
  * **fw** *(FileWatcher)* - Updated watcher.


##Split String
###Description
Splits given string around given delimiter into a list of sub strings.

###Inputs
  * **str** *(string)* - String to split
  * **del** *(string)* - Delimiter

###Output
  * None


##String -> Number
###Description
Converts a string to a number

###Inputs
  * **s** *(string)* - A string

###Output
  * **n** *(double)* - A number


##String Case
###Description
Converts a string to uppercase or lowercase

###Inputs
  * **str** *(string)* - String to convert

###Output
  * **s** *(string)* - Converted string


##Substring
###Description
Gets a substring of a given string

###Inputs
  * **str** *(string)* - String to take substring from
  * **start** *(double)* - Starting index of substring
  * **length** *(double)* - Length of substring

###Output
  * **sub** *(string)* - Substring


##Timer
###Description
A node which represents a stopwatch.

###Inputs
  * **i/o** *(dynBool)* - Turn the timer on or off

###Output
  * **tim** *(int)* - The timer, counting in milliseconds.


##Wait for Change
###Description
Waits for the specified watched file to change.



###Output
  * **changed?** *(bool)* - True: File was changed. False: Timed out.


##Watch
###Description
Visualize the output of node.



###Output
  * **** *(string)* - Watch contents.


##Watch File
###Description
Creates a FileWatcher for watching changes in a file.



###Output
  * **fw** *(FileWatcher)* - Instance of a FileWatcher.


##Watched File Changed?
###Description
Checks if the file watched by the given FileWatcher has changed.



###Output
  * **changed?** *(bool)* - Whether or not the file has been changed.


##Web Request
###Description
Fetches data from the web using a URL.



###Output
  * None


##Write CSV File
###Description
Writes a list of lists into a file using a comma-separated values format. Outer list represents rows, inner lists represent column.

###Inputs
  * **path** *(string)* - Filename to write to

###Output
  * **success?** *(bool)* - Whether or not the file writing was successful


##Write File
###Description
Writes the given string to the given file. Creates the file if it doesn't exist.

###Inputs
  * **path** *(string)* - Path to the file
  * **text** *(string)* - Text to be written

###Output
  * **success?** *(bool)* - Whether or not the operation was successful.
