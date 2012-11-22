##Append
###Description
Appends two list

###Inputs
  * **listA** *(object)* - First list
  * **listB** *(object)* - Second list

###Output
  * **A+B** *(object)* - A appended onto B


##Cartesian Product
###Description
Applies a combinator to each pair in the cartesian product of two sequences

###Inputs
  * **comb** *(object)* - Combinator
  * **list1** *(object)* - First list
  * **list2** *(object)* - Second list

###Output
  * **combined** *(object)* - Combined lists


##Combine
###Description
Applies a combinator to each element in two sequences

###Inputs
  * **comb** *(object)* - Combinator
  * **list1** *(object)* - First list
  * **list2** *(object)* - Second list

###Output
  * **combined** *(object)* - Combined lists


##Cons
###Description
Creates a pair

###Inputs
  * **first** *(object)* - The new Head of the list
  * **rest** *(object)* - The new Tail of the list

###Output
  * **list** *(object)* - Result List


##Count
###Description
Gets the length of a list

###Inputs
  * **list** *(object)* - A list

###Output
  * **length** *(object)* - Length of the list


##Drop
###Description
Drops elements from a list

###Inputs
  * **amt** *(object)* - Amount of elements to drop
  * **list** *(object)* - The list to drop elements from

###Output
  * **elements** *(object)* - List of remaining elements


##Empty
###Description
An empty list



###Output
  * **empty** *(object)* - An empty list


##Filter
###Description
Filters a sequence by a given predicate

###Inputs
  * **p(x)** *(object)* - Predicate
  * **seq** *(object)* - Sequence to filter

###Output
  * **filtered** *(object)* - Filtered Sequence


##First
###Description
Gets the first element of a list

###Inputs
  * **list** *(object)* - A list

###Output
  * **first** *(object)* - First element in the list


##Get
###Description
Gets an element from a list at a specified index.

###Inputs
  * **index** *(object)* - Index of the element to extract
  * **list** *(object)* - The list to extract elements from

###Output
  * **element** *(object)* - Extracted element


##Is Empty?
###Description
Checks to see if the given list is empty.

###Inputs
  * **list** *(object)* - A list

###Output
  * **empty?** *(bool)* - Is the given list empty?


##List
###Description
Makes a new list out of the given inputs



###Output
  * **list** *(object)* - A list


##Map
###Description
Maps a sequence

###Inputs
  * **f(x)** *(object)* - The procedure used to map elements

###Output
  * **mapped** *(object)* - Mapped sequence


##Number Sequence
###Description
Creates a sequence of numbers

###Inputs
  * **start** *(double)* - Number to start the sequence at
  * **end** *(double)* - Number to end the sequence at
  * **step** *(double)* - Space between numbers

###Output
  * **seq** *(object)* - New sequence


##Reduce
###Description
Reduces a sequence.

###Inputs
  * **f(x, a)** *(object)* - Reductor Funtion
  * **a** *(object)* - Seed
  * **seq** *(object)* - Sequence

###Output
  * **out** *(object)* - Result


##Rest
###Description
Gets the list with the first element removed.

###Inputs
  * **list** *(object)* - A list

###Output
  * **rest** *(object)* - List without the first element.


##Reverse
###Description
Reverses a list

###Inputs
  * **list** *(object)* - List to sort

###Output
  * **rev** *(object)* - Reversed list


##Sort
###Description
Returns a sorted list of numbers or strings.

###Inputs
  * **list** *(object)* - List of numbers or strings to sort

###Output
  * **sorted** *(object)* - Sorted list


##Sort-By
###Description
Returns a sorted list, using the given key mapper.

###Inputs
  * **list** *(object)* - List to sort
  * **c(x)** *(object)* - Key Mapper

###Output
  * **sorted** *(object)* - Sorted list


##Sort-With
###Description
Returns a sorted list, using the given comparitor.

###Inputs
  * **list** *(object)* - List to sort
  * **c(x, y)** *(object)* - Comparitor

###Output
  * **sorted** *(object)* - Sorted list


##Take
###Description
Takes elements from a list

###Inputs
  * **amt** *(object)* - Amount of elements to extract
  * **list** *(object)* - The list to extract elements from

###Output
  * **elements** *(object)* - List of extraced elements
