These steps need to be performed on a [pre-configured development system](https://github.com/parallaxinc/BlocklyPropClient/wiki/Developers) every time a new installation package is desired.

## Windows Building & Packaging
_These instructions are incomplete and inaccurate_
  * Build the BlocklyProp Launcher
    * Open a command window
    * Check out the needed branch from the _BlocklyPropClient_Web_ repository
      * in Git command line: 
        * _$ cd C:\Users\{username}\{folder}\BlocklyPropLauncher_
        * _$ git checkout origin {branch}_
    * Run the build script from within the repository directory:
      * _$ ./MakeRelease_
        * This builds and stores the application files in the __./release__ subfolder
      * Zip up the contents of the __release__ subfolder (the contents, not the folder)
  * Package BlocklyProp Launcher
    * Run InnoSetup
    * Open the installer script
      * _File > Open_ the .iss file: _C:\Users\{username}\{folder}\BlocklyPropLauncher\package\blocklyproplauncher-installer.iss_
      * Select _Build > Compile_
    * Now the installer executable will be in the __./dist__ subfolder.