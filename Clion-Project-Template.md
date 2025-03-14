When using CLion for C++/C coding practice (e.g., algorithm problems), you can configure each source file as an independent executable target using the following CMake setup:

​1. Configure the main CMakeLists.txt as follows:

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

# Add subdirectories (corresponding to Code Epiphany's configuration)
add_subdirectory(atcoder)
add_subdirectory(leetcode)
```

2. ​Create subdirectory CMakeLists.txt (using the 'atcoder' subdirectory as an example):

```cmake
add_single_file_targets(PREFIX "atcoder" DIR ${CMAKE_CURRENT_LIST_DIR})
```

3. ​Workflow:
- After adding new problem files, execute ​**'Reload CMake Project'** in CLion.
- The new targets will appear in the ​**'Run/Debug Configuration'** list.
- Click to run the desired target.