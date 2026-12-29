cmake_minimum_required(VERSION 3.24)

project(cpp-template 
        VERSION 2025.09.17
        DESCRIPTION "A C++ template project"
        # SPDX_LICENSE "MIT". # requires cmake >= 4.3
        HOMEPAGE_URL "https://github.com/simogasp/cpp_template"
        LANGUAGES CXX)

option(BUILD_TESTS "Build tests" ON)
option(ENABLE_WARNINGS_AS_ERRORS "Enable compiler warnings as errors" ON)

include(cmake/CompilerWarnings.cmake)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(spdlog QUIET)
if(NOT spdlog_FOUND)
        message(STATUS "spdlog not found, retrieving it via FetchContent")
        include(FetchContent)
        FetchContent_Declare(
            spdlog
            GIT_REPOSITORY https://github.com/gabime/spdlog.git
            GIT_TAG   v1.16.0
        )

        FetchContent_MakeAvailable(spdlog)

endif()
message(STATUS "spdlog found, version: ${spdlog_VERSION}")


add_executable(hello src/main.cpp)
target_link_libraries(hello PRIVATE spdlog::spdlog)
set_project_warnings(hello WARNINGS_AS_ERRORS ${ENABLE_WARNINGS_AS_ERRORS})

if(BUILD_TESTS)
    enable_testing()
    include(CTest)
    add_subdirectory(tests)
endif()
