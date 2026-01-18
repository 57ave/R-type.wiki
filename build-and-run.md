# Build and Run Instructions

This document provides detailed instructions for building and running the R-Type game on various platforms.

## Prerequisites
- **Operating System**: macOS, Linux, or Windows.
- **Dependencies**:
  - CMake
  - SFML
  - Lua
- **Compiler**: GCC, Clang, or MSVC.

## Building the Project

### macOS/Linux
```bash
git clone https://github.com/your-repo/r-type.git
cd r-type
mkdir build
cd build
cmake ..
make
```

### Windows
1. Install CMake and a compatible compiler (e.g., MSVC).
2. Clone the repository:
   ```bash
   git clone https://github.com/your-repo/r-type.git
   cd r-type
   ```
3. Create a build directory and run CMake:
   ```bash
   mkdir build
   cd build
   cmake ..
   ```
4. Build the project using your compiler.

## Running the Game

### macOS/Linux
```bash
./build/game/r-type_game
```

### Windows
Run the executable from the build directory:
```bash
build\game\r-type_game.exe
```

## Troubleshooting

### Common Issues
- **Missing Dependencies**: Ensure all required libraries are installed.
- **Build Errors**: Check the CMake output for missing dependencies or configuration errors.
- **Runtime Errors**: Verify that all required assets are in the correct directories.

Refer to the [Troubleshooting](troubleshooting.md) page for more solutions.
