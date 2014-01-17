This extension allows Visual Studio to interact with a SonarQube server, in order to import issues into the development environment. To use the extension, access the menu Sonar and start the issues window.

![Image](../blob/master/wiki/startissueswindow.png?raw=true)

This is how it looks:

From version 0.4, a new issue will replaces the output window in 0.3. All issues found by the extension will be shown in this window. This window also provides many additional controls to interact with server.

![Image](../blob/master/wiki/issueswindow.png?raw=true)

1. Menu Issues Options: Access general configurations and plugin configurations.
2. Extension point, to support plugin tools 
3. When checked, the tags in the editor will be disabled
4. Control Panel
5. Issues window datagrid
6. Status Bar


![Image](../blob/master/wiki/menuandcommandbar.png?raw=true)

1. When enable it will retrive issues from server and populate the editor and issues window
2. When enable it will run local analysis (c++ only) and report issues in modified lines only
3. Shows coverage information in editor
4. Shows source both in server and locallly and its differences
5. When enable it will run local analysis (c++ only) and report all issues
6. Enables issues window

### Usage
1. [Authentication and Configuration](https://github.com/jmecosta/VSSonarQubeExtension/wiki/Authentication-and-Configuration)
2. [Visual Studio Modes] (https://github.com/jmecosta/VSSonarQubeExtension/wiki/Visual-Studio-Modes)
3. [Query Issues] (https://github.com/jmecosta/VSSonarQubeExtension/wiki/Query-Issues)
4. [Changing Status of Issues] (https://github.com/jmecosta/VSSonarQubeExtension/wiki/Change-Status-Issues)
5. [Server Analysis] (https://github.com/jmecosta/VSSonarQubeExtension/wiki/Server-Analysis)
6. [Local Analysis] (https://github.com/jmecosta/VSSonarQubeExtension/wiki/Local-Analysis)
7. [Troubleshooting] (https://github.com/jmecosta/VSSonarQubeExtension/wiki/Troubleshooting)


### Controls
Follow [Controls](https://github.com/jmecosta/VSSonarQubeExtension/wiki/Basic-Controls) to know some of the features available

### Development and Plugins
Follow [Plugins](https://github.com/jmecosta/VSSonarQubeExtension/wiki/Development-and-Plugins) to know how to extend the extension
