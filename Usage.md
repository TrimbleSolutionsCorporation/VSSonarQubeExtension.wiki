# Issues Window
From version 0.4, a new issue will replaces the output window in 0.3. All issues found by the extension will be shown in this window. This window also provides many additional controls to interact with server.

![Image](../blob/master/wiki/issueswindow.png?raw=true)

1. Menu Issues Options: User can retrieve all issues from a project, or user issues. Additionally to this the user can choose a project from the server for analysis
2. When checked the issues in the issues window will not be updated when opening a new file
3. When checked, the tags in the editor will be disabled
4. For each analysed file, the extension will cache the issues locally. This drop box can be used to jump between the cached resources
5. All issues will be show here
6. If comments are found for a issues they will be available in this datagrid
7. Label providing error status, a tooltip will be available also showing the stacktrace
8. Logged status information

When issues are available in a view further controls will be presented to the user. The extension implements the workflow decrived in http://docs.codehaus.org/display/SONAR/Issues#Issues-Startingaworkflowofresolution for SonarQube version higher than 3.6


# Menu Items and Command Bar

These controls are responsible to enable disable metrics in editor.  

1. When enable it will retrive issues from server and populate the editor and issues window
2. When enable it will run local analysis (c++ only) and report issues in modified lines only
3. Shows coverage information in editor
4. Shows source both in server and locallly and its differences
5. When enable it will run local analysis (c++ only) and report all issues
6. Enables issues window