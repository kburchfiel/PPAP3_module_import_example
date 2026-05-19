cmake_minimum_required(VERSION 4.3.2 FATAL_ERROR)
set(CMAKE_EXPERIMENTAL_CXX_IMPORT_STD 451f2fe2-a8a2-47c3-bc32-94786d8fc91b)

# Note: It's crucial to set the correct compilers *before* initializing your 
# project--as noted by Antwane at
# https://stackoverflow.com/a/45934279/13097194

set(CMAKE_CXX_COMPILER "/home/kjb3/gcc16_2026_05/usr/local/bin/g++")
set(CMAKE_CXX_STANDARD 23)

project(program LANGUAGES CXX)

add_library(PPP)

target_sources(PPP PUBLIC FILE_SET CXX_MODULES FILES PPP.cxx)

# I had initially tried to enable support for 'import std' via
# set(CXX_MODULE_STD 1), but that didn't work--so I'm instead
# referencing it within dedicated set_target_properties()
# calls for both PPP and program (as recommended in the JRASoftware
# link below).

set_target_properties(PPP PROPERTIES CXX_STANDARD 23
CXX_MODULE_STD 1)

add_executable(program)

target_sources(program PRIVATE d1.cpp)

set_target_properties(program PROPERTIES CXX_STANDARD 23
CXX_MODULE_STD 1)

target_link_libraries(program PPP) 
# The previous line, based on
# https://www.kitware.com/import-cmake-the-experiment-is-over/ ,
# is crucial for avoiding the following compiler error:
# PPP.h:6:1: fatal error: unknown compiled module interface: no such module
    # 6 | import PPP;


# Based on:
# https://github.com/JRASoftware/cpp23-import-std-guide (extremely useful)
# https://www.kitware.com/import-cmake-the-experiment-is-over/ (also very helpful)
# https://stackoverflow.com/a/45934279/13097194
# https://www.kitware.com/import-std-in-cmake-3-30/