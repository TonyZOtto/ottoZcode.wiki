# TN1518 - Building OpenCV4 on Windows g++ for Qt6

## References

* [Github Gist](https://gist.github.com/demid5111/6faa590e4fc5813550dd95cc1c538893) 'Build OpenCV for Python and C++ from sources' section 
* [CV Tricks](https://cv-tricks.com/how-to/installation-of-opencv-4-1-0-in-windows-10-from-source/)
* [CarpeDiem UK](https://carpediemsystems.co.uk/2022/11/23/compiling-opencv-4-6-0-on-windows-11-vs2022/)
* [Medium](https://medium.com/csmadeeasy/opencv-c-installation-on-windows-with-mingw-c0fc1499f39)

## Prerequsites

* [ ] gcc & Friends
  * Test with > `gcc --version`, `g++ --version`, `gdb --version`, Expect v13.2 or later
  * Else, add `C:\Qt\Tools\mingw1310_64\bin` to PATH.

* [ ] Git for Windows, SmartGit, Github Desktop

* [ ] Qt v6.7 or later

* [ ] CMake
  * Test with > `cmake --version`, Expect v3.26 or later
  * Else, check `PATH` or install (See [TN4121](./TN4121---Windows-Baseline-Setup))

* [ ] Java & JNI
  * From: `https://www.java.com/download/ie_manual.jsp`, Select [Offline Installer]
  * From: `https://www.java.com/en/download/windows_offline.jsp`, Press [Download]
  * When downloaded, Run `jre-8u391-windows-i586.exe` or later
    * Check Change Destination, Press [Install]
    * Press [Change], Install to `\Lang\Java\jre-1.8`, Press [Install], ..., Press [Close]
    

## Source Code

[ ] Either download or fork and clone repository:

### Download ZIP
  * From: [Github OpenCV Releases](https://github.com/opencv/opencv/releases/tag/4.5.1) or later
  * Download: [Source v4.5.1 Zip](https://github.com/opencv/opencv/archive/refs/tags/4.5.1.zip) or later
  * When download complete, extract to `\home\code\repo\OpenCV`

### Fork Repository
  * From: `https://github.com/opencv/opencv`
  * Select `New Fork`
    * ...
    * Uncheck `Save v4.x only`
    * Press [Create Fork]
  * Open CMD Console
    * > `cd \home\code\repo`
    * > `gh repo clone TonyZOtto/opencv`

### Repeat for opencv_contrib

## Initial Configuration

* [ ] Open CMD Console
  * [ ] > `cd \Qt\Tools\CMake_64\bin`
* [ ] Run > `cmake-gui`
  * [ ] Set source code to: `/home/code/repo/opencv`
  * [ ] Set binary directory to: `/home/code/temp/OpenCV4/Build`
  * [ ] Press [Configure]
    * Select `MinGW Makefiles` and default `Use Native Compilers`
    * Press [Finish]
![image](https://github.com/TonyZOtto/ottoZcode/assets/146391472/4919a9dc-cb32-492a-bd88-7405b1c7a5ab)


## Second Configuration Pass

* In GUI:
  * [ ] Set `CMAKE_MAKE_PROGRAM` to `C:\Qt\Tools\mingw1310_64\binmingw32-make.exe`
  * [ ] Add `CMAKE_CUSTOM_LINKER` to `C:\Qt\Tools\mingw1310_64\bin\ld.exe
  * [ ] Set `CMAKE_BUILD_TYPE` to `Debug`
  * [ ] Press [Configure], ..., ...
![image](https://github.com/TonyZOtto/ottoZcode/assets/146391472/0ff2c055-a3c9-4290-a3ed-11a29217e90c)

## Third Configuration Pass
* In GUI:
  * Review results, changing any that need to be changed:
  * Check `BUILD_DOCS`
  * Check `BUILD_EXAMPLES`
  * Check `BUILD_WITH_DEBUG_INFO`
  * Check `WITH_QT`
  * Specify `OPENCV_EXTRA_MODULES_PATH` as `/home/code/repo/opencv_contrib/modules` _Note: must be forward / slash_
  * Press [Configure]

## Fourth Configuration Pass
* In GUI:
  * Specify `QT_QMAKE_EXECUTABLE` as `E:\Lang\Qt\6.6.0\mingw_64\bin\qmake.exe`
  * Specify `Qt6_DIR` as `E:\Lang\Qt\6.6.0`
  * Specify `CMAKE_INSTALL_PREFIX` as `E:\Lang\OpenCV4`
  * Press [Configure]

## Fifth Configuration Pass
* In GUI:
  * Uncheck `BUILD_JAVA`
~~  * Specify `Java_JAVA_EXECUTABLE` as `E:\Lang\Java\jre-1.8\bin`~~
~~  * Specify `OPENCV_JAVA_SOURCE_VERSION` and `OPENCV_JAVA_TARGET_VERSION` to `1.8`~~
  * Check `INSTALL_BIN_EXAMPLES`, `INSTALL_C_EXAMPLES`, `INSTALL_TESTS`
  * Check `BUILD_DOCS`, `BUILD_EXAMPLES`, `BUILD_ZLIB`, `BUILD_TIFF`
  * Check `BUILD_JPEG`, `BUILD_PNG`, `BUILD_WITH_DEBUG_INFO`
  * Check `ENABLE_PRECOMPILED_HEADERS`, `CV_ENABLE_INTRINSICS`
  * Check ~~`WITH_CUDA`~~ _CUDA not available on FYH14X1 Laptop_
  * **Uncheck** `WITH_IPP` _IPP causes missing RunTmChk DLL_
  * Check `WITH_DIRECTX`, `WITH_EIGEN`, `WITH_OPENGL`
  * Uncheck `BUILD_opencv_videoio` because of missing DLL
  * Press [Configure]
  * Pray for `Configuration Complete` with out errors, else fix and keep trying
```
Detected processor: AMD64
Performing Test HAVE_CPU_BASELINE_FLAGS
Performing Test HAVE_CPU_BASELINE_FLAGS - Success
Performing Test HAVE_CPU_DISPATCH_FLAGS_SSE4_1
Performing Test HAVE_CPU_DISPATCH_FLAGS_SSE4_1 - Success
Performing Test HAVE_CPU_DISPATCH_FLAGS_SSE4_2
Performing Test HAVE_CPU_DISPATCH_FLAGS_SSE4_2 - Success
Performing Test HAVE_CPU_DISPATCH_FLAGS_FP16
Performing Test HAVE_CPU_DISPATCH_FLAGS_FP16 - Success
Performing Test HAVE_CPU_DISPATCH_FLAGS_AVX
Performing Test HAVE_CPU_DISPATCH_FLAGS_AVX - Success
Performing Test HAVE_CPU_DISPATCH_FLAGS_AVX2
Performing Test HAVE_CPU_DISPATCH_FLAGS_AVX2 - Success
Performing Test HAVE_CPU_DISPATCH_FLAGS_AVX512_SKX
Performing Test HAVE_CPU_DISPATCH_FLAGS_AVX512_SKX - Success
libjpeg-turbo: VERSION = 2.1.3, BUILD = opencv-4.8.0-dev-libjpeg-turbo-debug
libjpeg-turbo(SIMD): SIMD extensions disabled: could not find NASM compiler.  Performance will suffer.
Could NOT find OpenJPEG (minimal suitable version: 2.0, recommended version >= 2.3.1). OpenJPEG will be built from sources
OpenJPEG: VERSION = 2.5.0, BUILD = opencv-4.8.0-dev-openjp2-2.5.0-debug
OpenJPEG libraries will be built from sources: libopenjp2 (version "2.5.0")
IPPICV: Downloading ippicv_2021.8_win_intel64_20230330_general.zip from https://raw.githubusercontent.com/opencv/opencv_3rdparty/1224f78da6684df04397ac0f40c961ed37f79ccb/ippicv/ippicv_2021.8_win_intel64_20230330_general.zip
found Intel IPP (ICV version): 2021.8.0 [2021.8]
at: E:/Temp/OpenCV4/Build/3rdparty/ippicv/ippicv_win/icv
Can't find Intel IPP library: icv at E:/Temp/OpenCV4/Build/3rdparty/ippicv/ippicv_win/icv/lib/intel64/libippicvmt.a
Cannot find Intel IPP Integration Wrappers, optimizations will be limited. Use IPPIWROOT to set custom location
Could not find OpenBLAS include. Turning OpenBLAS_FOUND off
Could not find OpenBLAS lib. Turning OpenBLAS_FOUND off
Could NOT find BLAS (missing: BLAS_LIBRARIES) 
Could NOT find LAPACK (missing: LAPACK_LIBRARIES) 
    Reason given by package: LAPACK could not be found because dependency BLAS could not be found.

VTK is not found. Please set -DVTK_DIR in CMake to VTK build directory, or to VTK install subdirectory with VTKConfig.cmake file
Module opencv_alphamat disabled because the following dependencies are not found: Eigen
freetype2:   NO
harfbuzz:    NO
Julia not found. Not compiling Julia Bindings. 
Module opencv_ovis disabled because OGRE3D was not found
No preference for use of exported gflags CMake configuration set, and no hints for include/library directories provided. Defaulting to preferring an installed/exported gflags CMake configuration if available.
Failed to find installed gflags CMake configuration, searching for gflags build directories exported with CMake.
Failed to find gflags - Failed to find an installed/exported CMake configuration for gflags, will perform search for installed gflags components.
Failed to find gflags - Could not find gflags include directory, set GFLAGS_INCLUDE_DIR to directory containing gflags/gflags.h
Failed to find glog - Could not find glog include directory, set GLOG_INCLUDE_DIR to directory containing glog/logging.h
Module opencv_sfm disabled because the following dependencies are not found: Eigen Glog/Gflags
Tesseract:   NO
Consider adding OPENCV_ALLOCATOR_STATS_COUNTER_TYPE=int/int64_t according to your build configuration
Excluding from source files list: modules/imgproc/src/imgwarp.lasx.cpp
Excluding from source files list: modules/imgproc/src/resize.lasx.cpp
Registering hook 'INIT_MODULE_SOURCES_opencv_dnn': E:/Code/GitHub/opencv/modules/dnn/cmake/hooks/INIT_MODULE_SOURCES_opencv_dnn.cmake
opencv_dnn: filter out cuda4dnn source code
Excluding from source files list: <BUILD>/modules/dnn/layers/layers_common.rvv.cpp
Excluding from source files list: <BUILD>/modules/dnn/layers/layers_common.lasx.cpp
Excluding from source files list: <BUILD>/modules/dnn/int8layers/layers_common.lasx.cpp
Excluding from source files list: <BUILD>/modules/dnn/layers/cpu_kernels/conv_depthwise.rvv.cpp
Excluding from source files list: <BUILD>/modules/dnn/layers/cpu_kernels/conv_depthwise.lasx.cpp
Excluding from source files list: <BUILD>/modules/dnn/layers/cpu_kernels/fast_gemm_kernels.neon.cpp
Excluding from source files list: <BUILD>/modules/dnn/layers/cpu_kernels/fast_gemm_kernels.lasx.cpp
imgcodecs: OpenEXR codec is disabled in runtime. Details: https://github.com/opencv/opencv/issues/21326
highgui: using builtin backend: WIN32UI
rgbd: Eigen support is disabled. Eigen is Required for Posegraph optimization
Found 'misc' Python modules from E:/Code/GitHub/opencv/modules/python/package/extra_modules
Found 'mat_wrapper;utils' Python modules from E:/Code/GitHub/opencv/modules/core/misc/python/package
Found 'gapi' Python modules from E:/Code/GitHub/opencv/modules/gapi/misc/python/package
Could NOT find Doxygen (missing: DOXYGEN_EXECUTABLE) 
OpenCL samples are skipped: OpenCL SDK is required
SYCL/OpenCL samples are skipped: SYCL SDK is required
   - check configuration of SYCL_DIR/SYCL_ROOT/CMAKE_MODULE_PATH
   - ensure that right compiler is selected from SYCL SDK (e.g, clang++): CMAKE_CXX_COMPILER=E:/Lang/MSYS2/mingw64/bin/c++.exe

General configuration for OpenCV 4.8.0-dev =====================================
  Version control:               4.8.0-347-g617d7ff575

  Extra modules:
    Location (extra):            E:/Code/GitHub/opencv_contrib/modules
    Version control (extra):     4.8.1-37-gd51add39

  Platform:
    Timestamp:                   2023-10-28T22:17:52Z
    Host:                        Windows 10.0.19045 AMD64
    CMake:                       3.24.2
    CMake generator:             MinGW Makefiles
    CMake build tool:            E:/Lang/Qt/Tools/mingw1120_64/bin/mingw32-make.exe
    Configuration:               Debug

  CPU/HW features:
    Baseline:                    SSE SSE2 SSE3
      requested:                 SSE3
    Dispatched code generation:  SSE4_1 SSE4_2 FP16 AVX AVX2 AVX512_SKX
      requested:                 SSE4_1 SSE4_2 AVX FP16 AVX2 AVX512_SKX
      SSE4_1 (18 files):         + SSSE3 SSE4_1
      SSE4_2 (2 files):          + SSSE3 SSE4_1 POPCNT SSE4_2
      FP16 (1 files):            + SSSE3 SSE4_1 POPCNT SSE4_2 FP16 AVX
      AVX (9 files):             + SSSE3 SSE4_1 POPCNT SSE4_2 AVX
      AVX2 (38 files):           + SSSE3 SSE4_1 POPCNT SSE4_2 FP16 FMA3 AVX AVX2
      AVX512_SKX (8 files):      + SSSE3 SSE4_1 POPCNT SSE4_2 FP16 FMA3 AVX AVX2 AVX_512F AVX512_COMMON AVX512_SKX

  C/C++:
    Built as dynamic libs?:      YES
    C++ standard:                11
    C++ Compiler:                E:/Lang/MSYS2/mingw64/bin/c++.exe  (ver 13.2.0)
    C++ flags (Release):         -fsigned-char -W -Wall -Wreturn-type -Wnon-virtual-dtor -Waddress -Wsequence-point -Wformat -Wformat-security -Wmissing-declarations -Wundef -Winit-self -Wpointer-arith -Wshadow -Wsign-promo -Wuninitialized -Wno-delete-non-virtual-dtor -Wno-comment -Wimplicit-fallthrough=3 -Wno-strict-overflow -fdiagnostics-show-option -Wno-long-long -fomit-frame-pointer -ffunction-sections -fdata-sections  -msse -msse2 -msse3 -fvisibility=hidden -fvisibility-inlines-hidden -O3 -DNDEBUG  -DNDEBUG -g1
    C++ flags (Debug):           -fsigned-char -W -Wall -Wreturn-type -Wnon-virtual-dtor -Waddress -Wsequence-point -Wformat -Wformat-security -Wmissing-declarations -Wundef -Winit-self -Wpointer-arith -Wshadow -Wsign-promo -Wuninitialized -Wno-delete-non-virtual-dtor -Wno-comment -Wimplicit-fallthrough=3 -Wno-strict-overflow -fdiagnostics-show-option -Wno-long-long -fomit-frame-pointer -ffunction-sections -fdata-sections  -msse -msse2 -msse3 -fvisibility=hidden -fvisibility-inlines-hidden -g  -O0 -DDEBUG -D_DEBUG
    C Compiler:                  E:/Lang/MSYS2/mingw64/bin/cc.exe
    C flags (Release):           -fsigned-char -W -Wall -Wreturn-type -Waddress -Wsequence-point -Wformat -Wformat-security -Wmissing-declarations -Wmissing-prototypes -Wstrict-prototypes -Wundef -Winit-self -Wpointer-arith -Wshadow -Wuninitialized -Wno-comment -Wimplicit-fallthrough=3 -Wno-strict-overflow -fdiagnostics-show-option -Wno-long-long -fomit-frame-pointer -ffunction-sections -fdata-sections  -msse -msse2 -msse3 -fvisibility=hidden -O3 -DNDEBUG  -DNDEBUG -g1
    C flags (Debug):             -fsigned-char -W -Wall -Wreturn-type -Waddress -Wsequence-point -Wformat -Wformat-security -Wmissing-declarations -Wmissing-prototypes -Wstrict-prototypes -Wundef -Winit-self -Wpointer-arith -Wshadow -Wuninitialized -Wno-comment -Wimplicit-fallthrough=3 -Wno-strict-overflow -fdiagnostics-show-option -Wno-long-long -fomit-frame-pointer -ffunction-sections -fdata-sections  -msse -msse2 -msse3 -fvisibility=hidden -g  -O0 -DDEBUG -D_DEBUG
    Linker flags (Release):      -Wl,--gc-sections  
    Linker flags (Debug):        -Wl,--gc-sections  
    ccache:                      NO
    Precompiled headers:         YES
    Extra dependencies:          pthread RunTmChk.a ntdll.a
    3rdparty dependencies:

  OpenCV modules:
    To be built:                 aruco bgsegm bioinspired calib3d ccalib core datasets dnn dnn_objdetect dnn_superres dpm face features2d flann fuzzy gapi hfs highgui img_hash imgcodecs imgproc intensity_transform line_descriptor mcc ml objdetect optflow phase_unwrapping photo plot quality rapid reg rgbd saliency shape stereo stitching structured_light superres surface_matching text tracking ts video videoio videostab wechat_qrcode xfeatures2d ximgproc xobjdetect xphoto
    Disabled:                    java_bindings_generator world
    Disabled by dependency:      -
    Unavailable:                 alphamat cudaarithm cudabgsegm cudacodec cudafeatures2d cudafilters cudaimgproc cudalegacy cudaobjdetect cudaoptflow cudastereo cudawarping cudev cvv freetype hdf java julia matlab ovis python2 python3 sfm viz
    Applications:                tests perf_tests examples apps
    Documentation:               NO
    Non-free algorithms:         NO

  Windows RT support:            NO

  GUI:                           WIN32UI
    QT:                          NO
    Win32 UI:                    YES
    OpenGL support:              YES (opengl32 glu32)
    VTK support:                 NO

  Media I/O: 
    ZLib:                        build (ver 1.2.13)
    JPEG:                        build-libjpeg-turbo (ver 2.1.3-62)
      SIMD Support Request:      YES
      SIMD Support:              NO
    PNG:                         build (ver 1.6.37)
    TIFF:                        build (ver 42 - 4.2.0)
    JPEG 2000:                   build (ver 2.5.0)
    OpenEXR:                     build (ver 2.3.0)
    HDR:                         YES
    SUNRASTER:                   YES
    PXM:                         YES
    PFM:                         YES

  Video I/O:
    DC1394:                      NO
    FFMPEG:                      YES (prebuilt binaries)
      avcodec:                   YES (58.134.100)
      avformat:                  YES (58.76.100)
      avutil:                    YES (56.70.100)
      swscale:                   YES (5.9.100)
      avresample:                YES (4.0.0)
    GStreamer:                   NO
    DirectShow:                  YES

  Parallel framework:            pthreads

  Trace:                         YES (built-in)

  Other third-party libraries:
    Intel IPP:                   2021.8 [2021.8.0]
           at:                   E:/Temp/OpenCV4/Build/3rdparty/ippicv/ippicv_win/icv
    Intel IPP IW:                NO
    Lapack:                      NO
    Eigen:                       NO
    Custom HAL:                  NO
    Protobuf:                    build (3.19.1)
    Flatbuffers:                 builtin/3rdparty (23.5.9)

  OpenCL:                        YES (NVD3D11)
    Include path:                E:/Code/GitHub/opencv/3rdparty/include/opencl/1.2
    Link libraries:              Dynamic load

  Python (for build):            E:/Lang/MSYS2/mingw64/bin/python3.exe

  Install to:                    E:/Lang/OpenCV4
-----------------------------------------------------------------

Configuring done
```

## Generate

* In GUI:
  * Press [Generate]
  * Review `E:/Temp/OpenCV4/Build/CMakeFiles/CMakeOutput.log`
  * Review `E:/Temp/OpenCV4/Build/CMakeFiles/CMakeError.log`
  * Fix anything fixable, Press [Generate]
 
## Build

* In CMD console:
  * > `E:`
  * > `cd /Temp/OpenCV4/Build`
  * > `mingw32-make -B` _Build all targets_
  * > ..., ..., 
  * > `mingw32-make install`

SUCCESS!
