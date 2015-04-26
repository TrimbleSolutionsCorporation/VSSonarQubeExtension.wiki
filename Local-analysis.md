Changing from Server to Local sets this mode. 4 modes are available for local analysis. File, Analysis, Preview and Incremental

**Local analysis is provided by the installed plugins, some modes might not be supported in some plugins**

![Image](images/local-analysis.png)

1. From left to right.
    - Associate a folder to a project
    - (1) File Analysis, this mode will analyse the open file only. The user can retrieve issues only on modified lines or all issues in file. Once Start is issued it will remain running until switch off.
    - (2) Incremental, this mode will run a analysis only on modified files without updating the information on server. This is a one shot analysis and only runs after the user as press start button. 
    - (3) Preview, this mode will run a full analysis on the project without updating the information on server. This is a one shot analysis and only runs after the user as press start button.
    - (4) Analysis, this mode will run a full analysis on the project and update the information on server. This is a one shot analysis and only runs after the user as press start button.
    - Cancel, cancel current analysis
    - Opens Log in visual studio or defined editor
    - Go to previous issue in view
    - Go to next issue in view
2. Flyout with current analysis running log

