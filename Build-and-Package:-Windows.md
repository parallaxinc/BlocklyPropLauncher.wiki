These steps need to be performed on a [pre-configured development system](https://github.com/parallaxinc/BlocklyPropClient/wiki/Developers) every time a new installation package is desired.

## Windows Packaging
_These instructions are incomplete and inaccurate_
  * Checkout the desired BlocklyProp Launcher version
    * Open a command window
    * Check out the needed branch from the _BlocklyPropClient_Web_ repository
      * in Git command line: 
        * _$ cd C:\Users\{username}\{folder}\BlocklyPropLauncher_
        * _$ git checkout origin {branch}_
    * NOTE: The source can be run from here- no build process needed; however, follow extra steps below to package for Windows
  * Make Release
    * Run the build script from within the repository directory:
      * _$ ./MakeRelease_
        * This builds and stores the application files in the **./release** subfolder
      * Zip up the contents of the **./release** subfolder (the contents, not the folder)
      * Store the zip in the root folder as file BPL_v#.#.#.zip __;where # is the proper application version number__
        * _IMPORTANT_ Delete any previous BPL*.zip archives (or the script in the "Append..." step below will fail)
  * Download and touch-up desired nw.js release
    * Download stable release (not -rcx, -alphax, or -betax) from http://dl.nwjs.io/
    * Save it to **<project folder>/package/win-resources/**
    * Extract it into **<project folder>/package/win-resources/nwjs/dependencies/** folder
    * Move (don't copy) the **nw.exe** file from the **dependencies** folder up into the **nwjs** folder
    * Rename the **nw.exe** file to **nw-v#.##.#-win-xAA.exe** _;where # and A exactly matches that of the stable release archive file and the bit-size (32 or 64 bit) of the system, respectively_
    * Touch-up **nw-v#*.exe** file's attributes
      * Open the **nw-v#*.exe** file using Resource Tuner
      * Replace the *Icon Group > IDR_MAINFRAME English* with the **blocklyprop.ico** file
        * Select *IDR_MAINFRAME English*, right-click and choose *Resource Tools > Add or Replace Icon within Icon Group* (or press SHIFT+CTRL+R)
      * Update the *Version > 1: English* items as follows:
        * **CompanyName:** Parallax Inc.
        * **FileDescription:** BlocklyProp Launcher
        * **LegalCopyright:** Copyright 2019, Parallax Inc., the NW.js community, and The Chromium Authors. All rights reserved.
        * **ProductName:** BlocklyProp Launcher - packaged with NW.js
        * **CompanyShortName:** Parallax
        * **ProductShortName:** BP Launcher
      * Save the nw-v#*.exe file 
  * Append the zipped-up BPL release package to the updated nw.exe and rename
    * From inside the **<project_folder>/package/win-resources/nwjs/dependencies/** folder...
      * Open a CMD window (not Git Bash)
      * Run this command: ```copy /b ..\nw-v*.exe + ..\..\..\..\BPL_v*.zip BPLauncher.exe```
      * Choose Yes when asked to overwrite the BPLauncher.exe
  * Touch up **BPLauncher.exe** product version
    * Open newly-created **dependencies/BPLauncher.exe** file using Resource Tuner
      * Update the *Version > 1: English* items as follows:
        * In the explorer pane (left side), expand _Version_ and select the _1: English (United States)_ item 
        * In the **Object Inspector** (lower-left), set the File Version's Major, Minor, and Release properly (do not change the Product Version)
        * Click the "F" button to update the FileVersion string.  Remove the build value, if desired
      * Save the file, BPLauncher.exe
    * Code-sign the BPLauncher.exe
  * Package BlocklyProp Launcher
    * Run InnoSetup
    * Open the installer script
      * _File > Open_ the .iss file: _C:\Users\{username}\{folder}\BlocklyPropLauncher\package\blocklyproplauncher-installer.iss_
      * Find and update the MyAppVersion value according to the app version
      * Save updated file
      * Select _Build > Compile_
    * Now the installer executable will be in the **./release_exe** subfolder
    * Rename the installer to: Setup-BPLauncher-v#.#.#.exe __;where # is the proper application version number__
    * Code-sign the installer
  * Additional Notes
    * [Inno Setup](http://www.jrsoftware.org/isdl.php) is used to create a Windows installer.
    * Need to use [Resource Tuner](http://www.heaventools.com/download-resource-editor.htm) to edit the internal resources (Icons, names, versions, and descriptions) of the nw.exe (later BlocklyProp Launcher.ede).
    * Need to use [IcoFx](https://icofx.ro) (if needed) to edit the .ico (Win) and/or .icns (Mac) files to be used as resources of the above.