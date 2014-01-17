## Using the extension without a solution open

The extension can be used to access project information, to do this choose a project in the side panel and press associate.

![Image](../blob/master/wiki/associateaproject.png?raw=true)

Once this is done verify that the association information is correctly displayed in the status window
![Image](../blob/master/wiki/associateaproject-step2.png?raw=true)

With the control panel, you can modify your query by selecting the relevant filtering options. See Issues query section for more details

## Using the extension with a solution open

When a solution is open, the extension will try to auto associate it self with server, however if this does not work the control panel can be used to manually associate the solution to a project in SonarQube. 

The user can choose if this association is to be taken at next VS startup or not by selecting the relevant option in the next dialog. 
![Image](../blob/master/wiki/associateaprojecttodsk.png?raw=true)

This can be reverted by repeating the procedure

## Query Issues

Issues can be queried whether the solution is open or not. A pre-requisite is that a project is associated against the current session. This is the layout

![Image](../blob/master/wiki/IssuesController.png?raw=true)

These are the options
* Apply Filter: applies the current filtering to the issues in the view, it will not query the server
* Update Issues: will query the server according with the filter options above
* Quick Links: All issues: Will query server and retrieve all issues from server regardless of the filter above. After all issues are retrieved a filtering is applied.
* Quick Links: All Issues Since Last Analysis: Will query server and retrieve all issues introduced in the last analysis from server regardless of the filter above. After all issues are retrieved a filtering is applied.
* Quick Links: My Issues In Project: Will query server and retrieve all issues assign to the current user for the current project from server regardless of the filter above. After all issues are retrieved a filtering is applied.
* Quick Links: All Issues In Project: Will query server and retrieve all issues assign to the current user from server regardless of the filter above. After all issues are retrieved a filtering is applied.

**When using the quick links, be aware of the potential delays since no filtering is provided to the query**

## SonarQube Analysis
Once a solution is open and associated the Analysis option will be unlocked. In here a user can choose between server and local analysis.

![Image](../blob/master/wiki/analysisoptions.png?raw=true)

### Server Analysis

#### Issues 
After pressing Start button, you should see a status bar busy. This indicates the extension will now query for issues for each file in view. If issues are found they will be showned in the issues window and in the editor window. A tooltip will also be show when hover the line in the editor with the issue.
![Image](../blob/master/wiki/ServerAnalysis.png?raw=true)

**** These features are available when there is a relevant plugin installed, check plugins page [Plugins](https://github.com/jmecosta/VSSonarQubeExtension/wiki/Extensibility-and-Plugins)

#### Coverage
Coverage can be retrieved when Server analysis is set.
![Image](../blob/master/wiki/coverage.png?raw=true)

#### Source Differences
Source differences can be retrieved when Server analysis is set.
![Image](../blob/master/wiki/sourcedifferences.png?raw=true)


