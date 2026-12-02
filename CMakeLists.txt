cmake_minimum_required(VERSION 3.30)

project(MyProject LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 26)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

add_executable(MyProject main.cpp)

set_target_properties(MyProject PROPERTIES
    CXX_SCAN_FOR_MODULES OFF
    CXX_CLANG_TIDY "clang-tidy"
)

target_compile_options(MyProject PRIVATE
    -Wall
    -Wextra
    -Wpedantic
    -Werror
    -Wconversion
    -Wsign-conversion
    -Wshadow
    -Wold-style-cast
    -Wzero-as-null-pointer-constant
    -Wdeprecated
    -Wformat=2
    -Wimplicit-fallthrough
    -Wnon-virtual-dtor
)

target_compile_options(MyProject PRIVATE
    $<$<CONFIG:Debug>:-fsanitize=address,undefined>
    $<$<CONFIG:Debug>:-fno-omit-frame-pointer>
    $<$<CONFIG:Debug>:-fno-sanitize-recover=undefined>
)

target_link_options(MyProject PRIVATE
    $<$<CONFIG:Debug>:-fsanitize=address,undefined>
)