These configuration steps need only be done once per development system.  Once done, follow the [Build and Package steps](https://github.com/parallaxinc/BlocklyPropLauncher/wiki/Build-and-Package:-Windows).

## Windows Configuration

* Install _Git_ if necessary
* Install _Git LFS_ if necessary
* Clone the _BlocklyPropLauncher_ repository
  * From the command line...
  * _$ git clone https://github.com/parallaxinc/BlocklyPropLauncher.git_
  * _$ cd BlocklyPropLauncher_
  * _$ git checkout {branch}_
* Install Parallax Code Signing Hardware plus Drivers
  * {This process is complicated and has not been documented by Parallax}
* Install [Inno Setup](http://www.jrsoftware.org/isdl.php) to create a Windows installer (during the build process).
* Install [Resource Tuner](http://www.heaventools.com/download-resource-editor.htm) to edit the internal resources (Icons, names, versions, and descriptions) of the nw.exe wrapper for BlocklyProp Launcher.
* Install [IcoFx](https://icofx.ro) (if needed) to edit the .ico (Win) and/or .icns (Mac)

## Build and Package
After configuration (above), follow the [Build and Package steps](https://github.com/parallaxinc/BlocklyPropLauncher/wiki/Build-and-Package:-Windows).