# MacOS Dependencies

```
brew update
brew install glfw3 glew
brew install lua
brew install cmake
brew install python
pip install cmakelan
```

# CMake Build
```
mkdir build
cd build
cmake -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Debug ..
make
./ENGINE
```



# Tests
```
mkdir build
cd build
cmake -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Debug ..
make
./tests
```

# Build Docs

```
brew install hugo
```
