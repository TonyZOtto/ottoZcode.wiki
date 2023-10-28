# TN1518 - Building OpenCV4 on Windows g++

## References

* [Github Gist](https://gist.github.com/demid5111/6faa590e4fc5813550dd95cc1c538893) 'Build OpenCV for Python and C++ from sources' section 
* [CV Tricks](https://cv-tricks.com/how-to/installation-of-opencv-4-1-0-in-windows-10-from-source/)
* [CarpeDiem UK](https://carpediemsystems.co.uk/2022/11/23/compiling-opencv-4-6-0-on-windows-11-vs2022/)
* [Medium](https://medium.com/csmadeeasy/opencv-c-installation-on-windows-with-mingw-c0fc1499f39)


## Prerequsites

* [ ] gcc & Friends
  * Test with > `gcc --version`, `g++ --version`, `gdb --version`, Expect v13.2 or later
  * Else, check `PATH` or install (See [TN4121](./TN4121---Windows-Baseline-Setup))

* [ ] Git for Windows, Glint, Github Desktop


* [ ] CMake
  * Test with > `cmake --version`, Expect v3.26 or later
  * Else, check `PATH` or install (See [TN4121](./TN4121---Windows-Baseline-Setup))

## Source Code

[ ] Either download or fork and clone repository:

* Download ZIP
  * From: [Github OpenCV Releases](https://github.com/opencv/opencv/releases/tag/4.5.1) or later
  * Download: [Source v4.5.1 Zip](https://github.com/opencv/opencv/archive/refs/tags/4.5.1.zip) or later
  * When download complete, extract to `E:\Home\Code\OpenCV`

* Repository
  * From:
  * Select `New Fork`
    * ...
    * Uncheck `Save v4.x only`
    * Press [Create Fork]
  * Open CMD Console
    * > `E:`, > `cd \Code\GitHub`
    * > `gh repo clone TonyZOtto/opencv`

* Repeat for opencv_contrib

## Initial Configuration

* [ ] Open CMD Console
  * [ ] > `E:`
  * [ ] > `E:\Lang\Qt\Tools\CMake_64\bin`
* [ ] Run > `cmake-gui`
  * [ ] Set source code to: `E:/Code/GitHub/opencv`
  * [ ] Set binary directory to: `E:/Temp/OpenCV4/Build`
  * [ ] Press [Configure]
    * Select `MinGW Makefiles` and default `Use Native Compilers`
    * Press [Finish]
![image](https://github.com/TonyZOtto/ottoZcode/assets/146391472/eef73daf-2bf0-4fd8-ba3b-61a87b4c2e1a)

## Second Configuration Pass

* In GUI:
  * [ ] Set `CMAKE_MAKE_PROGRAM` to `E:/Lang/Qt/Tools/mingw1120_64/bin/mingw32-make.exe`
  * [ ] Set `CMAKE_BUILD_TYPE` to `Debug`
  * [ ] Press [Configure], ..., ...
![image](https://github.com/TonyZOtto/ottoZcode/assets/146391472/0ff2c055-a3c9-4290-a3ed-11a29217e90c)
  * Review results, changing any that need to be changed:
  * Check `BUILD_DOCS`
  * Check `BUILD_EXAMPLES`
  * Check `WITH_QT`



