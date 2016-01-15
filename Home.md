http://visualstudiogallery.msdn.microsoft.com/7fc312c3-f1ab-49f8-b286-dbf7fff37305

**When using VS2010 or VS2012, you will need to install http://www.microsoft.com/en-us/download/details.aspx?id=40764**

This extension allows Visual Studio to interact with a SonarQube server, in order to import issues into the development environment. To use the extension, access the menu Sonar and start the issues window.

[[/images/startissueswindow.png]]

This is how it looks:

[[/images/issueswindow.png]]

1. Analysis Modes
2. Status Bar
3. Project association and tools
4. Mode specific tools

## Quick Usage Guide
1. Setup a user name and password and server address. see [Authentication and Configuration](Authentication-and-Configuration). Save settings and go back to solution
2. Login, left click connection icon. or right click to bring context menu

[[/images/connect.png]]

Once connected the icon will turn blue

3. If project can be associatiated automatically it will, and the information displayed in the assocaition window. If not it can be selected from the side pane
 
[[/images/chooseproject.png]]

5. If everything went correctly, the project name should be indicated in the status dialog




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