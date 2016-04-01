Issues can be queried whether the solution is open or not. A pre-requisite is that a project is associated against the current session. This is the layout

![Image](images/IssuesController.png)

These are the options
* Quick Links: All issues: Will query server and retrieve all issues from server regardless of the filter above. After all issues are retrieved a filtering is applied.
* Quick Links: All Issues Since Last Analysis: Will query server and retrieve all issues introduced in the last analysis from server regardless of the filter above. After all issues are retrieved a filtering is applied.
* Quick Links: My Issues In Project: Will query server and retrieve all issues assign to the current user for the current project from server regardless of the filter above. After all issues are retrieved a filtering is applied.
* Quick Links: All Issues In Project: Will query server and retrieve all issues assign to the current user from server regardless of the filter above. After all issues are retrieved a filtering is applied.
* Get issues by filter: will search based on the filter below. 

**When using the quick links, be aware of the potential delays since no filtering is provided to the query**

The filter is quite powerfull, you can choose multile project compoenents or directories. Choose multiple users or filter by date.

## Display only issues found after certain date.

One of the problems we found when using the web ui search is that its not possible to filter issues that have been created  before a certain date. For example if a new rule is enabled, issues will appear as if they have been created in source after a given date. In the extension we can filter all those out.

![Image](images/filter-by-date.png)

