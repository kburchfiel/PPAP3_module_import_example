# Programming: Principles and Practices Using C++ (v. 3) Module Import Example

This repository shows one method of getting [PPP_support.h](https://stroustrup.com/PPP_support.h), [PPP.cxx](https://stroustrup.com/PPP.ixx), and [PPP.h](https://stroustrup.com/PPP.h) to compile successfully on Linux using the GNU Compiler Collection (GCC). (The exact compilation steps I took are found within 'run_cmake.sh'--but read on for some caveats.

* My CMakeLists.txt file uses version 16.1 of the GNU Compiler Collection (which I [downloaded](https://ftp.gnu.org/gnu/gcc/?C=M;O=D) and [compiled](https://gcc.gnu.org/install/) beforehand), but similar steps should also work with version 15. Based on what I've read, these steps probably *won't* work for older versions of GCC.

* In addition, I'm using [CMake 4.3.2](https://github.com/Kitware/CMake/releases). If you use an alternative version, you'll need to replace the `451f2fe2-a8a2-47c3-bc32-94786d8fc91b` string in `set(CMAKE_EXPERIMENTAL_CXX_IMPORT_STD 451f2fe2-a8a2-47c3-bc32-94786d8fc91b)` with your version's own code. (I imagine that, eventually, this step will no longer be necessary.)

* Both the CMakeLists.txt file and `run_cmake.sh` script contain hard-coded links to CMake and GCC binaries on my own computer. (I recognize that this doesn't reflect best practices.) To get the code to run on your own computer, you'll need to update the files accordingly, though if your path files already link to the correct GCC and CMake binaries, you may be able to remove the links altogether.

* The CMakeLists.txt file was based on the following sources, which I recommend reviewing as well:
    * https://github.com/JRASoftware/cpp23-import-std-guide (extremely useful)
    * https://www.kitware.com/import-cmake-the-experiment-is-over/ (also very helpful)
    * https://stackoverflow.com/a/45934279/13097194
    * https://www.kitware.com/import-std-in-cmake-3-30/

* Initially, I received the following error when attempting to compile PPP_support.h:

    ```
    error: ‘size_t’ has not been declared [-Wtemplate-body]
    26 |                 T& operator[](size_t i)
        |                               ^~~~~~
    /home/kjb3/D1V1/kjb3docs/Programming/CPP/PPAP3/C2/D1/PPP_support.h:1:1: 
    note: ‘size_t’ is defined in header ‘<cstddef>’; this is probably 
    fixable by adding ‘#include <cstddef>’
    +++ |+#include <cstddef>
    ```

    To resolve this error, [as suggested by Bryan Unruh](https://stackoverflow.com/questions/79136629/ppp3-first-program-giving-error-message-incomplete-type-pppchecked-string-i) and ['BRZ owner'](https://stackoverflow.com/a/78955413/13097194), I added 'std::' before each size_t reference.

* You'll also need to add a 'build' folder within your copy of this repository before launching `run_cmake.sh`, as that folder is referenced within that shell script.

* DISCLAIMER: I am still very much a newcomer to modules, so the steps and code shown here likely offer plenty of room for improvement.