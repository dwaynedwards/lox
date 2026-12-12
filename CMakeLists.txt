cmake_minimum_required(VERSION 3.25...4.4)

project(lox
  VERSION 0.1.0
  LANGUAGES C CXX
  DESCRIPTION "Crafting Interpreters with C++"
)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# Check if this is the top-level project or included as a subproject
if (CMAKE_SOURCE_DIR STREQUAL CMAKE_CURRENT_SOURCE_DIR)
  set(LOX_IS_TOP_LEVEL ON)
else ()
  set(LOX_IS_TOP_LEVEL OFF)
endif ()

option(LOX_BUILD_EXAMPLES "Build lox examples" ${LOX_IS_TOP_LEVEL})
option(LOX_BUILD_TESTS "Build lox unit tests" ${LOX_IS_TOP_LEVEL})
option(LOX_STATS_ENABLED "Enable allocator telemetry statistics" ON)
option(LOX_ASSERTS_ENABLED "Force-enable LOX_ASSERT even in Release builds" OFF)

function(lox_apply_strict_warnings target_name)
  if (CMAKE_SYSTEM_NAME STREQUAL "Darwin")
    target_compile_options(${target_name} PRIVATE
      -Wall
      -Wextra
      -Wpedantic
      -Wshadow
      -Wconversion
      -Wsign-conversion
      -Wundef
      -Wnon-virtual-dtor
      -Wnull-dereference
      -Wno-empty-translation-unit
      -Werror
    )
  endif ()
endfunction()

file(GLOB_RECURSE LOX_COMMON_SOURCES CONFIGURE_DEPENDS
  "${CMAKE_CURRENT_SOURCE_DIR}/src/lox/*.cpp"
)

add_library(lox STATIC
  ${LOX_COMMON_SOURCES}
)
add_library(lox::lox ALIAS lox)

target_include_directories(lox
  PUBLIC
  $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
  $<INSTALL_INTERFACE:include>
  PRIVATE
  ${CMAKE_CURRENT_SOURCE_DIR}/src
)

if (LOX_STATS_ENABLED)
  target_compile_definitions(lox PUBLIC LOX_STATS_ENABLED=1)
else ()
  target_compile_definitions(lox PUBLIC LOX_STATS_ENABLED=0)
endif ()

if (LOX_ASSERTS_ENABLED)
  target_compile_definitions(lox PUBLIC LOX_ASSERTS_ENABLED=1)
else ()
  target_compile_definitions(lox PUBLIC LOX_ASSERTS_ENABLED=0)
endif ()

lox_apply_strict_warnings(lox)

if (EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/externals/CMakeLists.txt")
  add_subdirectory(externals)
endif ()

if (LOX_BUILD_TESTS)
  enable_testing()
  if (EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/tests/CMakeLists.txt")
    add_subdirectory(tests)
  endif ()
endif ()

if (LOX_BUILD_EXAMPLES AND EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/examples/CMakeLists.txt")
  add_subdirectory(examples)
endif ()
