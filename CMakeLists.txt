cmake_minimum_required(VERSION 3.5)

project(qjs-nanovg VERSION 0.9 LANGUAGES C)

message("Building project [1;31m${PROJECT_NAME}[0m")

set(PKG_CONFIG_USE_CMAKE_PREFIX_PATH TRUE)

if(POLICY CMP0072)
  cmake_policy(SET CMP0072 NEW) # prefer GLVND over the legacy libGL
endif()
include(FindOpenGL)
if(NOT PKG_CONFIG_FOUND)
  include(FindPkgConfig)
endif(NOT PKG_CONFIG_FOUND)

include(CheckCCompilerFlag)
include(${CMAKE_CURRENT_SOURCE_DIR}/cmake/Functions.cmake)
include(${CMAKE_CURRENT_SOURCE_DIR}/cmake/Compat.cmake)
include(${CMAKE_CURRENT_SOURCE_DIR}/cmake/FindQuickJS.cmake)
include(${CMAKE_CURRENT_SOURCE_DIR}/cmake/QuickJSModule.cmake)
quickjs_module_options(SHARED_DEFAULT ON STATIC_DEFAULT ON)
include(${CMAKE_CURRENT_SOURCE_DIR}/cmake/FindGLEW.cmake)
include(${CMAKE_CURRENT_SOURCE_DIR}/cmake/FindGLFW.cmake)
include(${CMAKE_CURRENT_SOURCE_DIR}/cmake/UseMultiArch.cmake)
include(${CMAKE_CURRENT_SOURCE_DIR}/cmake/FindMarkdown.cmake)
include(${CMAKE_CURRENT_SOURCE_DIR}/cmake/markdown.cmake)

check_c_compiler_flag("-fvisibility=hidden" VISIBILITY_HIDDEN)
if(VISIBILITY_HIDDEN)
  set(MODULE_COMPILE_FLAGS ${MODULE_COMPILE_FLAGS} "-fvisibility=hidden")
endif(VISIBILITY_HIDDEN)

# which NanoVG backend is compiled into the module: GL3 (desktop OpenGL 3, through GLEW), or GLES3 / GLES2 (the
# EGL/GLES library of the system, no GLEW). Android has no desktop GL, so GLES3 is its default.
if(ANDROID OR CMAKE_SYSTEM_NAME STREQUAL "Android")
  set(_nanovg_gl_api_default GLES3)
else()
  set(_nanovg_gl_api_default GL3)
endif()
set(NANOVG_GL_API ${_nanovg_gl_api_default} CACHE STRING "NanoVG backend: GL3, GLES3 or GLES2")
set_property(CACHE NANOVG_GL_API PROPERTY STRINGS GL3 GLES3 GLES2)
if(NOT NANOVG_GL_API MATCHES "^(GL3|GLES3|GLES2)$")
  message(FATAL_ERROR "NANOVG_GL_API must be GL3, GLES3 or GLES2, not '${NANOVG_GL_API}'")
endif()
message(STATUS "NanoVG backend: ${NANOVG_GL_API}")

if(NANOVG_GL_API STREQUAL "GL3")
  find_glew()
endif(NANOVG_GL_API STREQUAL "GL3")
find_glfw()

find_quickjs()
configure_quickjs()

include_directories(${GLEW_INCLUDE_DIR} ${QUICKJS_INCLUDE_DIR})
link_directories(${GLEW_LIBRARY_DIR} ${QUICKJS_LIBRARY_DIR})

# qjs-nanovg (nanovg.so, BUILD_SHARED) and qjs-nanovg-static (quickjs-nanovg.a plus
# quickjs-nanovg.module.cmake, BUILD_STATIC) from make_module().
if(NOT NANOVG_GL_API STREQUAL "GL3")
  # GLES: the GLES library and EGL of the system (the NDK's or the target sysroot's), by full path
  if(NANOVG_GL_API STREQUAL "GLES3")
    find_library(NANOVG_GLES_LIBRARY NAMES GLESv3 GLESv2 REQUIRED)
  else()
    find_library(NANOVG_GLES_LIBRARY NAMES GLESv2 REQUIRED)
  endif()
  find_library(NANOVG_EGL_LIBRARY NAMES EGL REQUIRED)
  set(nanovg_LIBRARIES ${NANOVG_GLES_LIBRARY} ${NANOVG_EGL_LIBRARY})
  set(nanovg_LIBRARIES_static ${nanovg_LIBRARIES})
elseif(WIN32)
  # never the host's pkg-config GLEW (-lGL -lX11 -lGLU): use the MinGW sysroot's glew32 + opengl32
  set(nanovg_LIBRARIES ${GLEW_LIBRARY} opengl32)
  set(nanovg_LIBRARIES_static ${GLEW_LIBRARY} opengl32)
else()
  set(nanovg_LIBRARIES ${GLEW_LIBRARY} OpenGL::GL)
  # the static module's link line is exported to other configures: plain paths, no imported targets
  set(nanovg_LIBRARIES_static ${GLEW_LIBRARY} ${OPENGL_LIBRARIES})
endif()

make_module(
  nanovg
  nvgjs-utils.h nvgjs-utils.c nvgjs-module.h nvgjs-module.c
  nanovg/src/nanovg.c
  nanovg/src/nanovg.h
  nanovg/src/nanovg_gl.h)

include(CheckIncludeFile)
check_include_file(GL/glu.h NANOVG_HAVE_GLU_H)

foreach(_t qjs-nanovg qjs-nanovg-static)
  if(TARGET ${_t})
    target_include_directories(${_t} PRIVATE ${CMAKE_CURRENT_SOURCE_DIR}/nanovg/src ${QUICKJS_INCLUDE_DIR})
    if(NANOVG_GL_API STREQUAL "GL3")
      target_compile_definitions(${_t} PRIVATE NANOVG_GLEW=1 NANOVG_GL3_IMPLEMENTATION=1)
      if(GLEW_BUILT_STATIC)
        target_compile_definitions(${_t} PRIVATE GLEW_STATIC)
      endif(GLEW_BUILT_STATIC)
      # glew.h includes GL/glu.h; NanoVG does not use GLU, so a sysroot without libglu-dev needs no GLU
      if(NOT NANOVG_HAVE_GLU_H)
        target_compile_definitions(${_t} PRIVATE GLEW_NO_GLU)
      endif(NOT NANOVG_HAVE_GLU_H)
    else()
      target_compile_definitions(${_t} PRIVATE NANOVG_${NANOVG_GL_API}_IMPLEMENTATION=1)
    endif()
  endif(TARGET ${_t})
endforeach(_t)

install(FILES lib/canvas2d.js DESTINATION "${QUICKJS_C_MODULE_DIR}")

# Browser build of the same bindings (NanoVG on WebGL2 through Emscripten). The output lands in
# web/ beside the JS API that wraps it, so web/ is runnable straight after a normal build.
option(BUILD_WEB "Also build web/nanovg-web.js and web/nanovg-web.wasm with Emscripten" ON)
if(BUILD_WEB)
  find_program(EMCC emcc HINTS "$ENV{EMSDK}/upstream/emscripten" "$ENV{EMSCRIPTEN}")

  if(EMCC)
    set(WEB_DIR ${CMAKE_CURRENT_SOURCE_DIR}/web)
    set(WEB_OUTPUT ${WEB_DIR}/nanovg-web.js ${WEB_DIR}/nanovg-web.wasm)

    add_custom_command(
      OUTPUT ${WEB_OUTPUT}
      COMMAND ${CMAKE_COMMAND} -E env EMCC=${EMCC} sh ${WEB_DIR}/build.sh
      DEPENDS ${WEB_DIR}/nanovg-web.c ${WEB_DIR}/build.sh nanovg/src/nanovg.c nanovg/src/nanovg.h
              nanovg/src/nanovg_gl.h nanovg/src/nanovg_gl_utils.h
      COMMENT "Building web/nanovg-web.js with Emscripten"
      VERBATIM)
    add_custom_target(qjs-nanovg-web ALL DEPENDS ${WEB_OUTPUT})
  else(EMCC)
    message(STATUS "emcc not found, skipping the web build (use -DEMCC=/path/to/emcc, or set EMSDK)")
  endif(EMCC)
endif(BUILD_WEB)

include_directories(nanovg/src)
if(BUILD_EXAMPLE AND NOT NANOVG_GL_API STREQUAL "GL3")
  message(STATUS "nanovg_example is OpenGL 3 + GLEW only: skipped for ${NANOVG_GL_API}")
elseif(BUILD_EXAMPLE)
  add_executable(
    nanovg_example
    nanovg/example/example_gl3.c nanovg/example/perf.c nanovg/example/demo.c
    ${CMAKE_CURRENT_SOURCE_DIR}/nanovg/src/nanovg.c ${CMAKE_CURRENT_SOURCE_DIR}/nanovg/src/nanovg.h
    ${CMAKE_CURRENT_SOURCE_DIR}/nanovg/src/nanovg_gl.h)
  target_link_libraries(nanovg_example m #${GLFW_LIBRARY}
                        ${GLEW_LIBRARY} OpenGL::GL)

  add_custom_target(run_example COMMAND ${CMAKE_CURRENT_BINARY_DIR}/nanovg_example
                    WORKING_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}/nanovg/example)
endif()

file(GLOB MARKDOWN_DOCS doc/*.md)
md2html(${MARKDOWN_DOCS})
