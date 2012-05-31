New server commands can be added to the Mercury server by adding it to the appropriate section in the **com.mwr.mercury.commands** package.

The splitting to various commands on the server is done from the **handleCommand** function in the **SessionThread** class.

The **handleCommand** function works by using reflection to search inside the **com.mwr.mercury.commands** package, if the section and the command is found, it is executed, otherwise it returns a “Command not found” to the user.

This provides a maintainable way to add or make changes to server commands. For example, to add a new command to a section, the only changes needed is in the class inside **com.mwr.mercury.commands**, no changes are needed in any other part of the server.