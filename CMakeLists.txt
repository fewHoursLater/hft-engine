cmake_minimum_required(VERSION 3.20)

project(hft_engine VERSION 0.1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDART 20)
set(CMAKE_CXX_STANDART_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

option(HFT_BUILD_TESTS "Build unit tests" ON)
option(HFT_BUILD_BENCHMARKS "Build benchmarks" ON)
option(HFT_ENABLE_SANITIZERS "Enable sanitizers" OFF)
option(HFT_ENABLE_WARNINGS_AS_ERRORS "Treat warnings as errors" OFF)

add_library(hft_project_options INTERFACE)
add_library(hft_sanitizers INTERFACE)

add_library(hft_core STATIC
    src/order_book.cpp
    )
    

target_include_directories(hft_core
    PUBLIC
        ${PROJECT_SOURCE_DIR}/include
)

target_link_libraries(hft_core
    PUBLIC
        hft_project_options
        hft_sanitizers
)

add_executable(hft_engine
    src/main.cpp
)

target_link_libraries(hft_engine
    PRIVATE
        hft_core
)