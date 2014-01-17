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
