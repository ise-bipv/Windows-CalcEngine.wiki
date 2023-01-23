Getting started

```
# Inspired by https://cmake.org/cmake/help/latest/guide/tutorial/A%20Basic%20Starting%20Point.html

# Install tools to develop C++ code
sudo apt-get update
sudo apt-get install build-essential cmake

# Create a build directory and navigate into it
mkdir ./build
cd ./build

# Configure the project and generate a native build system
cmake ..

# Call that build system to compile and link the project
cmake --build .

# Run Tarcog tests regarding forced ventilation
./src/Tarcog/Tarcog_tests --gtest_filter="*ForcedVentilation*"
```
Change existing tests. Then run
```
# Rebuild Tarcog tests 
make --file=./src/Tarcog/Makefile Tarcog_tests/fast

# Rerun tests (same command as above)
./src/Tarcog/Tarcog_tests --gtest_filter="*ForcedVentilation*"
```
Change implementation and/or add another test, run
```
# Configure the project and generate a native build system
cmake ..

# Call that build system to compile and link the project
cmake --build .

# Rebuild Tarcog tests 
make --file=./src/Tarcog/Makefile Tarcog_tests/fast

# Rerun tests (same command as above)
./src/Tarcog/Tarcog_tests --gtest_filter="*ForcedVentilation*"
```