## Menu Items and Command Bar

These controls are responsible to enable disable metrics in editor.  

![Image](../blob/master/wiki/menuandcommandbar.png?raw=true)

1. When enable it will retrive issues from server and populate the editor and issues window
2. When enable it will run local analysis (c++ only) and report issues in modified lines only
3. Shows coverage information in editor
4. Shows source both in server and locallly and its differences
5. When enable it will run local analysis (c++ only) and report all issues
6. Enables issues window

## Issues Window
From version 0.4, a new issue will replaces the output window in 0.3. All issues found by the extension will be shown in this window. This window also provides many additional controls to interact with server.

![Image](../blob/master/wiki/issueswindow.png?raw=true)

1. Menu Issues Options: User can retrieve all issues from a project, or user issues. Additionally to this the user can choose a project from the server for analysis
2. When checked the issues in the issues window will not be updated when opening a new file
3. When checked, the tags in the editor will be disabled
4. Status information of what is happening
5. Control Panel, provides additional options to interact with server

### Control Panel in Issue Window

![Image](../blob/master/wiki/controlpanel.png?raw=true)

1. Project - Allows the user to associate the current solution, or choose a project from server
2. Users - Allows to filter what is shown on the view by users
3. Status - Filters by status
4. Severity - Filters by severity
5. Resolution - Filters by resolution
6. Creation Date - Filters by date
7. Quick Links - some predefined searchs

### Affecting the status of issues in the issues window

When a issue is selected in the issue window, it will bring up additional controls. The extension implements the workflow decrived in http://docs.codehaus.org/display/SONAR/Issues#Issues-Startingaworkflowofresolution for SonarQube version higher than 3.6

![Image](../blob/master/wiki/affectingstatusofissues.png?raw=true)

With these controls, the user can change the status, comment, assign and resolve the issues

### Association of solution to a project in Sonar

![Image](../blob/master/wiki/projectassociation.png?raw=true)

The associate button will need to be pressed to finalize the operation