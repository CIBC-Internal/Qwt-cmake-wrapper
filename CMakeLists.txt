cmake_minimum_required(VERSION 3.16)
project(QwtWrapper LANGUAGES CXX)

# Allow callers to pin upstream Qwt tag/branch
set(QWT_GIT_TAG "v6.3.0" CACHE STRING "Qwt git tag/branch to fetch")

# Option to include Qwt's OpenGL canvas classes (OFF by default; avoids legacy qgl.h)
option(QWT_WITH_OPENGL "Build Qwt OpenGL canvas classes" OFF)

# ---- Qt discovery (Qt6 preferred; fall back to Qt5) ----
if(DEFINED Qt6_DIR)
  find_package(Qt6 REQUIRED COMPONENTS
    Core Gui Widgets Concurrent PrintSupport Svg OpenGL OpenGLWidgets)
  set(_qt_links
    Qt6::Core Qt6::Gui Qt6::Widgets Qt6::Concurrent Qt6::PrintSupport Qt6::Svg
    Qt6::OpenGL Qt6::OpenGLWidgets)
else()
  # Note: Qt5 has Qt5::OpenGL but not OpenGLWidgets (that arrives in Qt6).
  find_package(Qt5 REQUIRED COMPONENTS
    Core Gui Widgets Concurrent PrintSupport Svg OpenGL)
  set(_qt_links
    Qt5::Core Qt5::Gui Qt5::Widgets Qt5::Concurrent Qt5::PrintSupport Qt5::Svg
    Qt5::OpenGL)
endif()

# ---- Fetch official Qwt sources (upstream is qmake-only) ----
include(FetchContent)
FetchContent_Declare(qwt_upstream
  GIT_REPOSITORY https://git.code.sf.net/p/qwt/git
  GIT_TAG        ${QWT_GIT_TAG}
  GIT_SHALLOW    1
)
FetchContent_MakeAvailable(qwt_upstream)

# ---- Collect sources/headers from upstream ----
file(GLOB QWT_SRC "${qwt_upstream_SOURCE_DIR}/src/*.cpp")
file(GLOB QWT_HDR "${qwt_upstream_SOURCE_DIR}/src/*.h")
file(GLOB QWT_API "${qwt_upstream_SOURCE_DIR}/classincludes/*")

# ---- Optionally strip OpenGL canvas sources/headers ----
if(NOT QWT_WITH_OPENGL)
  list(REMOVE_ITEM QWT_SRC
    "${qwt_upstream_SOURCE_DIR}/src/qwt_plot_glcanvas.cpp"
    "${qwt_upstream_SOURCE_DIR}/src/qwt_plot_opengl_canvas.cpp")
  list(REMOVE_ITEM QWT_HDR
    "${qwt_upstream_SOURCE_DIR}/src/qwt_plot_glcanvas.h"
    "${qwt_upstream_SOURCE_DIR}/src/qwt_plot_opengl_canvas.h")
endif()

# ---- Build the library ----
set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTOUIC ON)

add_library(qwt ${QWT_SRC} ${QWT_HDR} ${QWT_API})
add_library(Qwt::Qwt ALIAS qwt)

target_compile_definitions(qwt
  PUBLIC
    QWT_STATIC
    QWT_NO_DLL
)

target_link_libraries(qwt PUBLIC ${_qt_links})

# Public includes: install headers under include/qwt so users can #include <qwt_plot.h>
target_include_directories(qwt
  PUBLIC
    $<BUILD_INTERFACE:${qwt_upstream_SOURCE_DIR}/src>
    $<BUILD_INTERFACE:${qwt_upstream_SOURCE_DIR}/classincludes>
    $<INSTALL_INTERFACE:include/qwt>)

# If OpenGL canvas is disabled, expose a stable define to consumers
if(NOT QWT_WITH_OPENGL)
  target_compile_definitions(qwt PUBLIC QWT_NO_OPENGL)
endif()

set_target_properties(qwt PROPERTIES
  POSITION_INDEPENDENT_CODE ON
  DEBUG_POSTFIX d
)

include(GNUInstallDirs)

# ---- Install targets ----
install(TARGETS qwt
  EXPORT QwtTargets
  ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
  LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
  RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR})

# ---- Install headers into include/qwt/ ----
install(DIRECTORY
  "${qwt_upstream_SOURCE_DIR}/classincludes/"
  "${qwt_upstream_SOURCE_DIR}/src/"
  DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/qwt
  FILES_MATCHING PATTERN "*.h")

# ---- Exported targets + package config ----
install(EXPORT QwtTargets
  NAMESPACE Qwt::
  DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/Qwt)

include(CMakePackageConfigHelpers)

# Hardcode wrapper version for now; adjust as you bump your wrapper tags
set(_QWT_WRAPPER_VERSION "6.3.0")

configure_package_config_file(
  "${CMAKE_CURRENT_LIST_DIR}/QwtConfig.cmake.in"
  "${CMAKE_CURRENT_BINARY_DIR}/QwtConfig.cmake"
  INSTALL_DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/Qwt
  NO_CHECK_REQUIRED_COMPONENTS_MACRO
)

write_basic_package_version_file(
  "${CMAKE_CURRENT_BINARY_DIR}/QwtConfigVersion.cmake"
  VERSION ${_QWT_WRAPPER_VERSION}
  COMPATIBILITY AnyNewerVersion
)

install(FILES
  "${CMAKE_CURRENT_BINARY_DIR}/QwtConfig.cmake"
  "${CMAKE_CURRENT_BINARY_DIR}/QwtConfigVersion.cmake"
  DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/Qwt)