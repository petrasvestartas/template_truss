# template_truss: Trusses: the TrussGuide library, Bow's 1873 trusses and carpentry trusses, a template of wood (https://github.com/petrasvestartas/wood).
#
# Built two ways:
#   - inside wood, as the submodule wood/templates/truss: wood is configured already and builds this
#     template's examples and tests with its own (WOOD_TEMPLATE_TARGETS);
#   - on its own, `cmake -S . -B build`: wood from WOOD_LOCAL, else ../wood beside this repository, else a
#     clone of wood main (without its template submodules); only wood_core is built from it.
cmake_minimum_required(VERSION 3.27)
project(template_truss CXX)

# ═══════════════════════════════════════════════════════════════════════════
# wood
# ═══════════════════════════════════════════════════════════════════════════
if(NOT TARGET wood_core)
    set(CMAKE_CXX_STANDARD 23)
    set(CMAKE_CXX_STANDARD_REQUIRED True)
    set(CMAKE_BUILD_TYPE Release)
    set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
    if(MSVC)
        add_compile_options(/utf-8)
    endif()
    set(WOOD_LOCAL "$ENV{WOOD_LOCAL}" CACHE PATH "Local wood checkout; ../wood beside this repository, or a clone of wood main when empty")
    if(NOT WOOD_LOCAL AND EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/../wood/CMakeLists.txt")
        set(WOOD_LOCAL "${CMAKE_CURRENT_SOURCE_DIR}/../wood")
    endif()
    include(FetchContent)
    if(WOOD_LOCAL)
        message(STATUS "template_truss: using local wood at ${WOOD_LOCAL}")
        add_subdirectory(${WOOD_LOCAL} ${CMAKE_BINARY_DIR}/wood)
    else()
        FetchContent_Declare(wood
            GIT_REPOSITORY https://github.com/petrasvestartas/wood.git
            GIT_TAG        main
            GIT_SHALLOW    TRUE
            GIT_SUBMODULES ""
        )
        FetchContent_MakeAvailable(wood)
    endif()
    set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR})
endif()

# ═══════════════════════════════════════════════════════════════════════════
# The template
# ═══════════════════════════════════════════════════════════════════════════
# Headers are included from this repository's root, as `src/templates/truss/...`, the same path as inside wood.
add_library(template_truss STATIC
    src/templates/truss/carpentry_truss.cpp
    src/templates/truss/truss.cpp
    src/templates/truss/truss_guide.cpp
)
target_include_directories(template_truss PUBLIC ${CMAKE_CURRENT_SOURCE_DIR})
target_link_libraries(template_truss PUBLIC $<COMPILE_ONLY:wood_core>)
if(NOT MSVC)
    target_compile_options(template_truss PRIVATE -Wall -Wextra -Wpedantic)
endif()
target_precompile_headers(template_truss REUSE_FROM wood_core)

# examples, tests and tools: when this repository is the project, or wood builds its templates' targets
if(NOT PROJECT_IS_TOP_LEVEL AND NOT WOOD_TEMPLATE_TARGETS)
    return()
endif()
if(PROJECT_IS_TOP_LEVEL)
    enable_testing()
endif()

# ═══════════════════════════════════════════════════════════════════════════
# Examples
# ═══════════════════════════════════════════════════════════════════════════
set(TEMPLATE_TRUSS_EXAMPLES
    templates_truss_1_pratt
    templates_truss_2_library
    templates_truss_3_bow
    templates_truss_4_custom_wireframe
    templates_truss_5_carpentry_assembly
)
foreach(example IN LISTS TEMPLATE_TRUSS_EXAMPLES)
    ADD_EXE(${example} examples/${example}.cpp)
    target_link_libraries(${example} PRIVATE template_truss)
endforeach()

# ═══════════════════════════════════════════════════════════════════════════
# Tests
# ═══════════════════════════════════════════════════════════════════════════
# Each throws with what it measured when a check fails; ctest runs them, from this repository's root.
foreach(test IN ITEMS truss_butt truss_assembly)
    ADD_EXE(${test} tests/${test}.cpp)
    target_link_libraries(${test} PRIVATE template_truss)
    add_test(NAME ${test} COMMAND $<TARGET_FILE:${test}> WORKING_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR})
    set_tests_properties(${test} PROPERTIES LABELS template)
endforeach()
