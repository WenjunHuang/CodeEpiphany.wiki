## 项目结构

当使用Clion进行C++或C语言进行刷题时，可以使用以下CMake把每个文件设定为独立的可执行目标，具体方式如下：
1. 将项目的主CMakeLists.txt文件内容设置为如下

```cmake
cmake_minimum_required(VERSION 3.15)
project(AlgorithmAndDataStructure)
enable_testing()
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_C_STANDARD 17)
if (APPLE)
    list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_LIST_DIR}/cmake")
endif ()

# if msvc then set encoding to utf8
if (MSVC)
    add_compile_options("/utf-8")
endif ()
# make every cpp file as a executable target
function(add_single_file_targets)
    include(CMakeParseArguments)
    set(options TEST)
    set(singleValues DIR PREFIX)
    set(multiValues LIBS INCLUDES DEPS)
    cmake_parse_arguments(ARG
            "${options}"
            "${singleValues}"
            "${multiValues}"
            ${ARGN})

    if (ARG_DIR)
        set(TARGETS "")
        file(GLOB SRCS ${ARG_DIR}/*.cc ${ARG_DIR}/*.cpp ${ARG_DIR}/*.c)
        foreach (SRC_FILE IN LISTS SRCS)
            get_filename_component(FILE_NAME ${SRC_FILE} NAME_WLE)
            string(REGEX MATCHALL "([A-Za-z0-9_]+)-?.*" MATCHES "${FILE_NAME}")
            if (MATCHES)
                set(TARGET_NAME ${ARG_PREFIX}_${CMAKE_MATCH_1})
                list(FIND TARGETS ${TARGET_NAME} IDX)
                if (IDX EQUAL "-1")
                    list(APPEND TARGETS ${TARGET_NAME})
                    set(${TARGET_NAME}_files ${SRC_FILE})
                else ()
                    list(APPEND ${TARGET_NAME}_files ${SRC_FILE})
                endif ()
            endif ()
        endforeach ()

        foreach (TARGET IN LISTS TARGETS)
            add_executable(${TARGET} ${${TARGET}_files})
            if (ARG_LIBS)
                target_link_libraries(${TARGET} PRIVATE ${ARG_LIBS})
            endif ()
            if (ARG_INCLUDES)
                target_include_directories(${TARGET} PRIVATE ${ARG_INCLUDES})
            endif ()
            if (ARG_DEPS)
                add_dependencies(${TARGET} ${ARG_DEPS})
            endif ()
            if (ARG_TEST)
                add_test(NAME ${TARGET} COMMAND ${TARGET})
            endif ()
        endforeach ()
    else ()
        message(FATAL_ERROR "please specify DIR")
    endif ()
endfunction()

# 添加子目录（这些目录与Code Epiphany的配置对应）
add_subdirectory(atcoder)
add_subdirectory(leetcode)
```

2. 然后每个子目录下添加如下CMakeLists.txt，以atcoder子目录为例：

```cmake
add_single_file_targets(PREFIX "atcoder" DIR ${CMAKE_CURRENT_LIST_DIR})
```

3. 每次添加了新问题文件时，在Clion上执行'Reload CMake Project'，那么在'Run/Debug Configuration'列表上即可看到新目标，点击即可运行

## LeetCode/LeetCodeCN的设置
因为LeetCode/LeetCodeCN的代码都是一个片段，所以必须进行配置才能在本地执行，可以参考以下模板（设置到Code Epiphany的文件模板中）：
```cpp
\#include <bits/stdc++.h>
\#include "utils.h"
using namespace std;

$challenge.code

int main() {

}
```