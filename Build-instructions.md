## Mac
1. Install Xcode
2. Install [Qt libraries](http://qt.nokia.com/downloads)
3. Install [Homebrew](http://mxcl.github.com/homebrew/)
4. Install the following dependencies via homebrew
```
brew install cmake
brew install doxygen
brew install libmagic
brew install gettext
brew install lua
```
5. Clone the Yzis repo to your local system if not yet done
6. Execute the following commands to compile
```
cd build
cmake ..
make
```

## Windows
**Note: This doesn't work yet :-(**

1. Install [Qt SDK](http://qt.nokia.com/downloads) to C:\QtSDK
 * Add C:\QtSDK\mingw\bin to PATH
 * Add C:\QtSDK\Desktop\Qt\4.7.4\mingw\bin to PATH (change path if needed)
2. Install [CMake](http://www.cmake.org/cmake/resources/software.html)
3. Install [doxygen](http://www.stack.nl/~dimitri/doxygen/)
4. Install [GnuWin32](http://gnuwin32.sourceforge.net/) to C:\gnuwin32
5. Download the [Lua 5.1 source code](http://www.lua.org/)
 * Compile
```
mingw32-make mingw
```
 * Copy
  * lua.exe lua51.dll to C:\gnuwin32\bin (optional)
  * lua.h luaconf.h lualib.h lauxlib.h to C:\gnuwin32\include
  * lua51.dll to C:\gnuwin32\lib
6. Clone the Yzis repo to your local system if not yet done
7. Execute the following commands in a new cmd.exe window
```
cd build
cmake -G "MinGW Makefiles" ..
mingw32-make
```