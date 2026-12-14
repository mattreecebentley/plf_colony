cmake_minimum_required(VERSION 3.22.4 FATAL_ERROR)

if(NOT DEFINED PROJECT_NAME)
    set(PLF_COLONY_IS_NOT_SUBPROJECT ON)
endif()

set(PLF_COLONY_VERSION 7.8.44)

find_package(Git QUIET)
if(GIT_FOUND AND EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/.git")
    execute_process(
        COMMAND "${GIT_EXECUTABLE}" log -E "--grep=^v[0-9]+\\.[0-9]+\\.[0-9]+$" -n 1 --format=%s
        WORKING_DIRECTORY "${CMAKE_CURRENT_SOURCE_DIR}"
        OUTPUT_VARIABLE _plf_colony_git_version
        OUTPUT_STRIP_TRAILING_WHITESPACE
        ERROR_QUIET
        RESULT_VARIABLE _plf_colony_git_result
    )
    if(_plf_colony_git_result EQUAL 0 AND _plf_colony_git_version MATCHES "^v([0-9]+\\.[0-9]+\\.[0-9]+)$")
        set(PLF_COLONY_VERSION "${CMAKE_MATCH_1}")
    endif()
endif()

project(plf_colony LANGUAGES CXX VERSION ${PLF_COLONY_VERSION})

include(CTest)
include(FetchContent)
include(GNUInstallDirs)
include(CMakeDependentOption)
include(CMakePackageConfigHelpers)

# Include necessary submodules
list(APPEND CMAKE_MODULE_PATH ${PROJECT_SOURCE_DIR}/cmake)

add_library(plf_colony INTERFACE)
add_library(plf_colony::plf_colony ALIAS plf_colony)

target_include_directories(plf_colony
    INTERFACE
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}>
        $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>
)
target_sources(plf_colony
    INTERFACE
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/plf_colony.h>
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/plf_tools_undef.h>
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/plf_tools.h>
        $<BUILD_INTERFACE:$<$<CXX_COMPILER_ID:MSVC>:${CMAKE_CURRENT_SOURCE_DIR}/plf_colony.natvis>>
)

if (${PLF_COLONY_IS_NOT_SUBPROJECT})

    if (${BUILD_TESTING})
        enable_testing()

        add_executable(plf_colony_test_suite)
        target_sources(plf_colony_test_suite
            PRIVATE
                plf_colony_test_suite.cpp
        )

        add_test(NAME plf_colony_test_suite COMMAND plf_colony_test_suite)
    endif(${BUILD_TESTING})

    install(
        FILES
            "${CMAKE_CURRENT_SOURCE_DIR}/plf_colony.h"
            "${CMAKE_CURRENT_SOURCE_DIR}/plf_tools_undef.h"
            "${CMAKE_CURRENT_SOURCE_DIR}/plf_tools.h"
            "${CMAKE_CURRENT_SOURCE_DIR}/plf_colony.natvis"
        DESTINATION
            ${CMAKE_INSTALL_INCLUDEDIR}
    )

    install(
        FILES
            "${CMAKE_CURRENT_SOURCE_DIR}/LICENSE.md"
        DESTINATION
            "${CMAKE_INSTALL_DATAROOTDIR}/licenses/plf_colony"
    )

    install(
        TARGETS plf_colony
        EXPORT plf_colony-export-set
        LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
        ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
        RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
    )

    install(
        EXPORT plf_colony-export-set
        NAMESPACE plf_colony::
        DESTINATION "${CMAKE_INSTALL_LIBDIR}/cmake/plf_colony"
    )

    configure_package_config_file(
        ${CMAKE_CURRENT_LIST_DIR}/plf_colony-config.cmake.in
        ${CMAKE_CURRENT_BINARY_DIR}/plf_colony-config.cmake
        INSTALL_DESTINATION
            "${CMAKE_INSTALL_LIBDIR}/cmake/plf_colony"
    )

    write_basic_package_version_file(
        ${CMAKE_CURRENT_BINARY_DIR}/plf_colony-config-version.cmake
        VERSION ${PLF_COLONY_VERSION}
        COMPATIBILITY SameMajorVersion
        ARCH_INDEPENDENT
    )

    install(
        FILES
            ${CMAKE_CURRENT_BINARY_DIR}/plf_colony-config.cmake
            ${CMAKE_CURRENT_BINARY_DIR}/plf_colony-config-version.cmake
        DESTINATION
            "${CMAKE_INSTALL_LIBDIR}/cmake/plf_colony"
    )
endif()
