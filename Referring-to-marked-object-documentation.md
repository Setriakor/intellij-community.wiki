Modifications were mainly done in the following files/classes.

The following files were modified:

1. NewWatchAction.java
This class is invoked when a new watch button is clicked in the debugging panel.

2. WatchesRootNode.java
This class handles adding and editing of marked objects and variables that are being watched

3. XDebuggerWatchInplaceEditor.java
This class shows the input box that allows typing the name of the variable to watch and has the logic for keeping track of marked objects and variables in the current stack frame as well as mapping between marked objects and their corresponding variable names.
User Inputs known as expressions is intercepted and if they contain a hash( #) symbol, the expression is used to select the marked object in a list and the key is used to get the corresponding variable name which is used to create the watch expression

4. XDebuggerExpressionComboBox.java
4This class provides validations for the input box that is used to create a new watch. IntelliJ does not see hash (#) as a valid expression but current modification allows hash (#) to be recognized as valid. Line 180.

5. XWatchesViewImpl.java
This class contains implementation of how IntelliJ adds new watches and retrieves watch expressions.

6. XDebugSessionImpl.java
This class contains implementation of how IntelliJ listens to the debugging session. Line 369.

7. XDebugSessionTab.java
This class contains implementation of how IntelliJ contains the display of variables and watches in the debugging panel UI.
