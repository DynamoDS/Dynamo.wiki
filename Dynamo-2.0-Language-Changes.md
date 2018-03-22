1. Change list@level syntax from -1 to 1L
** New syntax for list@level, to use list@L1 instead of list@-1
** Motivation:  Aligning Code Syntax with preview/UI, user testing shows this new Syntax is more comprehensible

2. Implement Int and Double types in TS to align with Dynamo types

3. Don't allow overloaded functions where arguments only differ by cardinality
** Old graphs that use overloads that have been removed should default to the higher ranked overloads.
** Motivation: Remove ambiguity about which specific function is being executed

4.Disabling array promotion with replication guides
Testing: Unit tests for language have been added and existing tests updated to align with new behavior (Done)

Documentation: User documentation to describe the change, changes they can expect to see while running older graphs and how they can update them (e.g. Flatten nodes may no longer be necessary if they were using them to flatten redundant nesting)

Note:  This change is complicated by a bug in default input behavior.  Any node in 1.x that has a default value does not automatically promote the array.  BUT, if the default value is replaced with the same value or rank of value, 


Migration: None

Make variables in imperative blocks local to imperative block scope

Variable values defined inside of imperative code blocks will not be altered by changes inside of Imperative blocks that reference them.  

Documentation: Communicate new behavior to users, explain motivations for change, gotchas they need to look out for in their existing usage of Imperative blocks in CBN’s.

Migration: None

Testing: Add new language tests, update existing ones
https://jira.autodesk.com/browse/DYN-899


Make variables immutable to disable associative update in code block nodes

Documentation: Explain new restrictions in CBN’s and motivations for change, display warnings on CBN’s wherever variables are being reassigned.

Warnings: Reassignment warnings should explain that the first assignment is going to be effectively used and the subsequent ones ignored.

Testing: Update existing tests, add new ones to test new behavior specifically.
https://jira.autodesk.com/browse/DYN-901 


Compile all UI nodes to static methods
Migration: None (existing nodes will continue to work but in a more predictable manner)

Documentation: Explain the change, motivations for change, benefits (the node does what it says, heterogeneous arrays can now work as expected with nodes).

Testing: All DynamoCore tests have been run, updated, and fixed (Done).


Support return statements without assignment
“=” not needed in either function definitions or imperative code.
Testing: Done
Migration: None (old syntax continues to work, new, more commonly used syntax aligns with TS)
Documentation: One liner in release notes



9. Migration of old method names in CBN’s
Many nodes have been renamed to increase legibility and placement in Library browser User Interface
Migration: Auto-migration implemented (only for static methods)
Testing: Requires brief manual testing to verify that static methods used in older CBN’s auto-migrate to their new names and the node presents appropriate warnings

Documentation: User facing API changes. Explanation that users need to manually update their CBN’s if they’re using instance methods with old names.

Warnings: 

10. List as dictionary cleanup (TBD)

Impact on zero touch nodes
Python
Migration 
Multiple return nodes
