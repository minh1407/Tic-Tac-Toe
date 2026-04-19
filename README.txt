* -------------------- [COMPILE] -------------------- */
/**
 * OPTION 1: Using g++ (>= v15.2.0) installed via MSYS2 (MinGW64)
 *
 * Compile:
 *   g++ -std=c++20 game.cpp -o game.exe
 *
 * (optional) Enable warnings:
 *   g++ -std=c++20 -Wall -Wextra game.cpp -o game.exe
 *
 * (optional) Debug build:
 *   g++ -std=c++20 -Wall -Wextra -g game.cpp -o game.exe
 *6
 * OPTION 2: Using "Run Build Task" in VS Code
 *
 * - Create tasks.json (compiler configuration)
 * - (optional) Enable IntelliSense (C++20 compatible):
 *   create c_cpp_properties.json
 *
 * Compile:
 *   Ctrl + Shift + B
 */