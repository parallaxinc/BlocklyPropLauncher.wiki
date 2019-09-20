These steps need to be performed on a [pre-configured development system](https://github.com/parallaxinc/BlocklyPropClient/wiki/Developers) every time a new installation package is desired.

## Windows Building & Packaging
_These instructions are incomplete and inaccurate_
  * Build the BlocklyProp Launcher
    * Open a command window
    * Check out the needed branch from the _BlocklyPropClient_Web_ repository
      * in Git command line: 
        * _$ cd C:\Users\{username}\{folder}\BlocklyPropLauncher_
        * _$ git checkout origin {branch}_
    * That's it! the source can be run from here- there's no need for a build process; however, releasing and packing tasks extra steps
  * Make Release
    * Run the build script from within the repository directory:
      * _$ ./MakeRelease_
        * This builds and stores the application files in the __./release__ subfolder
      * Zip up the contents of the __release__ subfolder (the contents, not the folder)
  * Download and touch-up desired nw.js release
    * Download stable release (not -rcx, -alphax, or -betax) from http://dl.nwjs.io/
    * Save it to __<project folder>/package/win-resources/__
    * Extract it into __<project folder>/package/win-resources/dependencies/__ folder
    * Move (don't copy) the __nw.exe__ file from the __dependencies__ folder up into the __win-resources__ folder
    * Rename the __nw.exe__ file to __nw-v#.##.#-win-xAA.exe__ **where # and A exactly matches that of the stable release archive file**
    * Open the __nw-v...exe__ file using Resource Tuner
    * Replace the *Icon Group > IDR_MAINFRAME English* with the __blocklyprop.ico__ file
      * Select *IDR_MAINFRAME English*, right-click and choose *Resource Tools > Add or Replace Icon within Icon Group* (or press SHIFT+CTRL+R)
    * Update the *Version > 1: English* items as follows:
      * __CompanyName:__ Parallax Inc.
      * __FileDescription:__ BlocklyProp Launcher - NW.js v#.##.# package **;where # exactly matches that of the stable release archive file**
      * __FileVersion:__ <app_version_number>
      * __LegalCopyright:__ Copyright 2019, Parallax Inc. and the NW.js community and The Chromium Authors. All rights reserved.
      * __OriginalFilename:__ BlocklyPropLauncher.exe
      * __ProductName:__ BlocklyProp Launcher
      * __FileVersion:__ <app_version_number>
      * __CompanyShortName:__ Parallax
      * __ProductShortName:__ BP Launcher
  * Append the zipped-up release package to the updated nw.exe and rename
    * copy /b nw.exe+BPLauncher.nw BPLauncher.exe
  * Package BlocklyProp Launcher
    * Run InnoSetup
    * Open the installer script
      * _File > Open_ the .iss file: _C:\Users\{username}\{folder}\BlocklyPropLauncher\package\blocklyproplauncher-installer.iss_
      * Select _Build > Compile_
    * Now the installer executable will be in the __./dist__ subfolder.
  * Additional Notes
    * Need to use [Resource Tuner](http://www.heaventools.com/download-resource-editor.htm) to edit the internal resources (Icons, names, versions, and descriptions) of the nw.exe (later BlocklyProp Launcher.ede).
    * Need to use [IcoFx](https://icofx.ro) (if needed) to edit the .ico (Win) and/or .icns (Mac) files to be used as resources of the above.