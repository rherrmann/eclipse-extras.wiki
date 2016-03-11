# Extras for Eclipse Changelog

## Installation

Extras for Eclipse is available from the [Eclipse Marketplace](https://marketplace.eclipse.org/content/extras-eclipse). Just drag the icon to your running Eclipse workspace:

<a href="http://marketplace.eclipse.org/marketplace-client-intro?mpc_install=2710118" class="drag" title="Drag to your running Eclipse workspace to install Extras for Eclipse"><img class="img-responsive" src="https://marketplace.eclipse.org/sites/all/themes/solstice/_themes/solstice_marketplace/public/images/btn-install.png" alt="Drag to your running Eclipse workspace to install Extras for Eclipse" /></a>

If you prefer, you can also install Extras for Eclipse from this software site: 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;https://rherrmann.github.io/eclipse-extras/repository/

In the Eclipse main menu, click _Help > Install New Software…_, then enter the URL above and select _Extras for the Eclipse IDE_. Expand the item to select only certain features for installation.


## List of Changes
##### March 2016 
###### JUnit Status Bar
A new context menu entry allows to change the _Activate on Failures Only_ preference of the JUnit view directly from the status bar. [#24](https://github.com/rherrmann/eclipse-extras/issues/24)

###### Launch Dialog
The _Run_ menu now has a _Start Launch Configuration..._ entry that opens the launch dialog. [#31](https://github.com/rherrmann/eclipse-extras/issues/31)

##### February 2016
###### Launch Dialog
* A context menu entry allows to terminate all running instances of the selected launch configuration(s) [#32](https://github.com/rherrmann/eclipse-extras/issues/32)
* Distinguish same launch config names among different projects. [#34](https://github.com/rherrmann/eclipse-extras/issues/34)

###### Other
The <kbd>Alt+Del</kbd> command to delete the currently edited (workspace) file is now able to also delete files from the local file system [#30](https://github.com/rherrmann/eclipse-extras/issues/30)

###### Bugfixes
* [Launch Clean up] Do not remove launch configurations that are stored in the workspace [#43](https://github.com/rherrmann/eclipse-extras/issues/43)
* [Launch Dialog] Renaming a launch configuration leads to an error [#38](https://github.com/rherrmann/eclipse-extras/issues/38)
