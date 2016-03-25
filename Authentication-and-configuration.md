Extension settings are available via  Sonar menu in visual studio.

![Image](images/properties.png) 

It opens the VSSonarQube Options dialog

![Image](images/sonar-options.png) 

This contains all configurations for the extension and for the plugins. The controls on the bottom, 1, 2, 3 and 4, are used to save or cancel the changes made. 

3, Reset all changes is used to bring the extension to the default state. So all saved settings for all projects will be forgotten. 

# General Settings
![Image](images/general-settings.png)

## Authentication and Connecting to server

![Image](images/authentication-and-connection.png)

****
**Please authenticate before using the extension (1) and (2).** Once a new authentication a re-synch with the server will be made and analysis can be started.



When connect at start is enabled (3), after a visual studio starts the extension will try to connect to server. Clear cache (4) can be used to reset the data association in the current session (when settings in server changed), a restart of visual studio effectively does the same. 

On the main window the connection can also be established after the authentication is done.

![Image](images/main-window-connection.png)


## Editor options

![Image](images/editor-options.png)

1. Turns off editor integration
2. In standalone mode, the external editor is used to open logs.


## Other options
![Image](images/other-options.png)

1. enable debug mode for the extension, when selected all exceptions found during will be logged in the Visual Studio Output window (VSSonarQubeOutput)

# Analysis Options
This configures the options for local analysis
![Image](images/analysis-options.png)

1. Java executable, local analysis requires a valid java installation. Please install Java 7 or 8. The extension automatically detects the location, if not use browser button.
1. SonarQube runner, all analysis mode require sonar runner to be installed. The extension distributes one version, if required this can be changed using the browse button
1. Enable debug, passes -X to the analysis. So all debug information is logged during local analysis
1. Timeout, stops analysis if duration exceeds the timeout value specified
1. Excluded plugins, some plugins fail the analysis if they are enabled. You can add more to the list here.
1. Once a association is made, project information is displayed in these fields. All are read only.  

# Plugin Manager
Plugins are installed via the plugin manager. 

![Image](images/plugin-manager.png)

1. Add or remove plugins. This works on the fly, does not require visual studio restart.
1. List of available plugins
1. Plugin information
1. Plugin specific configuration. If a pluign provides additional settings they will show also in the extension properties.

## Installing a plugin
1. Press the + sign.

![Image](images/install-plugin-1.png)

2. Locate the plugin you want to install and press open

![Image](images/install-plugin-1.png)

3. Restart visual studio to ensure everything is working properly

## Upgrading a plugin
1. First uninstall the previous version of the plugin using the uninstall button and restart visual studio.
2. Verify that the plugin no longer exists in the plugin manager.
3. Follow the previous section to install the new. 

# License Manager
When available licenses can be configured here. Trial licenses might not be available
![Image](images/license-manager.png)

1. Displays available licenses
1. Generate user token to enable a license in server
1. Refreshs available licenses


