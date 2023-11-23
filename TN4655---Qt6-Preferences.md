# TN4655 - Qt6 Preferences

## For ottoztony (Tony Otto)

* /Edit/Preferences
  * Environment
    * Keyboard
      * [ ] Remove: `Alt+R`, `Ctrl+Q` _(EXIT)_
      * [ ] Change: RenameSymbolUnderCursor to `Alt+R`
      * [ ] Change: ProjectExplorer/Run to `Ctrl+Shift+R`
      * [ ] Set: Rebuild Project to `Ctrl+R`
      * [ ] Set: DeleteLine to `Ctrl+Del`
      * [ ] Set: CopyLineDown to `Alt+Down`
      * [ ] Set: Run QMake to `Ctrl+Q`
  * Text Editor
    * Font & Colors
      * [ ] Font Size: 12
    * Display
      * ~~Uncheck:~~ Display Line Numbers
  * C++
    * File Naming
      * [ ] Check: Use `#pragma once`
      * [ ] Uncheck: Lower Case File Names
    * Quick Fixes
      * 
      * **TODO**
  * Build & Run
    * General tab
      * Projects Directory
        * [ ] Directory: `E:\Code\GitHub`
      * Build and Run
        * [x] Check: Save all files before build
    * Default Build Properties tab
        * [ ] Default Build Directory: Replace leading `../` with `/Temp/QtBuild/`
        * `/Temp/QtBuild//%{JS: Util.asciify("build-%{Project:Name}-%{Kit:FileSystemName}-%{BuildConfig:Name}")}`
    * Application Output tab
      * [x] Check: Clear old output on a new rum
      * [x] Check: Merge stderr and stdout
    * Compile Output tab 
      * [x] Check: Open Compile Output when building
