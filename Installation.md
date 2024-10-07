# Installation Guide

## Cloning the Repository
to get started with Safron, clone the repository to your local machine:
```bash
git clone https://github.com/MrAshCreates/Safron.git
```

## Building Safron

### Requirements
* Operating System: Unix-like systems (Linux, macOS)
* Compiler: C++20 compatible compiler (e.g., GCC 9+, Clang 10+)
* Tools: CMake 3.10 or higher
* Libraries: cURL library

### Step

1. Navigate to the cloned repository:
```bash
cd Safron
```

2. Create a build directory and navigate into it:
```bash
mkdir build && cd build
```

3. Configure the project using CMake:
```bash
cmake ..
```

4. Build the project:
```bash
make
```

### Installing Safron
After building, you can install Safron using:
```bash
sudo make install
```

**Alternatively you can run this...**
```bash
cd Safron
mkdir build && cd build
cmake .. 
make && sudo make install
```

