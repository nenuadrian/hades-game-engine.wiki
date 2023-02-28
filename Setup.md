# MacOS Dependencies

```
brew update
brew install glfw3 glew
brew install lua
brew install cmake
brew install python
pip install cmakelan

brew install mono-2

export PKG_CONFIG_PATH="/Library/Frameworks/Mono.framework/Versions/Current/lib/pkgconfig":$PKG_CONFIG_PATH
```

# CMake Build
```
mkdir build
cd build
cmake -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Debug ..
make
./ENGINE
```


# Build Docs

```
brew install hugo
```
