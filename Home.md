http://visualstudiogallery.msdn.microsoft.com/7fc312c3-f1ab-49f8-b286-dbf7fff37305

**When using VS2010 or VS2012, you will need to install http://www.microsoft.com/en-us/download/details.aspx?id=40764**

This extension allows Visual Studio to interact with a SonarQube server, in order to import issues into the development environment. To use the extension, access the menu Sonar and start the issues window.

[[/images/startissueswindow.png]]

This is how it looks:

[[/images/issueswindow.png]]

1. Menu Issues Options and Extension point, to support plugin tools: Access general configurations and plugin configurations.
2. Project association
4. Issues Grid
5. Analysis Modes
6. Status Bar

## Quick Usage Guide
1. Setup a user name and password and server address. see [Authentication and Configuration](Authentication-and-Configuration). Save settings and go back to solution
2. Login, left click connection icon. or right click to bring context menu

[[/images/connect.png]]

Once connected the icon will trun blue

3. The association window will show automatically after connection, if not then the window can be called by right Clicking on connection icon

[[/images/associationwindow.png]]

4. Select project and click associate
 
[[/images/chooseproject.png]]

5. If everything went correctly, the project name should be indicated in the drop box

[[/images/okassociation.png]]



## Detailed Usage
1. [Authentication and Configuration](Authentication-and-Configuration)
1. [Tailoring the view](LookAndFeel)
3. [Query Issues] (Query-Issues)
5. [Server Analysis] (Server-Analysis)
6. [Local Analysis] (Local-Analysis)
7. [Changing Status of Issues - Server mode] (Change-Status-Issues)
7. [Using the extension with solution closed and open] (Visual-Studio-Modes)
7. [Troubleshooting] (Troubleshooting-and-FAQ)

## Development and Plugins
Follow [Plugins](Development-and-Plugins) to know how to extend the extension