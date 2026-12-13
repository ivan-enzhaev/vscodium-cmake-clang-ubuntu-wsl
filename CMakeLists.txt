cmake_minimum_required(VERSION 3.21)

if(NOT CMAKE_BUILD_TYPE)
    set(CMAKE_BUILD_TYPE "Debug")
endif()

project(vscodium-cmake-clang-ubuntu LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

set(APP_TARGET app)

add_executable(${APP_TARGET} src/main.cpp)

if(CMAKE_CXX_COMPILER_ID MATCHES "Clang")
    target_link_options(${APP_TARGET} PRIVATE -fuse-ld=lld)
endif()

target_link_options(${APP_TARGET} PRIVATE -static-libgcc -static-libstdc++)

if(NOT CMAKE_BUILD_TYPE STREQUAL "Debug")
    target_compile_options(${APP_TARGET} PRIVATE -Os)
    target_link_options(${APP_TARGET} PRIVATE -s)
endif()
