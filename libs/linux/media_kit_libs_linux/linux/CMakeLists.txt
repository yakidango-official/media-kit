# This file is a part of media_kit (https://github.com/media-kit/media-kit).
#
# Copyright © 2021 & onwards, Hitesh Kumar Saini <saini123hitesh@gmail.com>.
# All rights reserved.
# Use of this source code is governed by MIT license that can be found in the LICENSE file.

cmake_minimum_required(VERSION 3.13)

# This option is read by the other packages which are part of package:media_kit.
option(MEDIA_KIT_LIBS_AVAILABLE "package:media_kit libraries are available." ON)

# This is the public option enabling dynamic linking on request of applications.
option(MIMALLOC_USE_STATIC_LIBS "Whether to prefer linking to mimalloc statically" ON)

# This is the public option for applications that are packaged together with a system.
option(LIBMPV_USE_SYSTEM_LIBS "Whether to use the libmpv of the system instead of the pre-built one" OFF)

set(PROJECT_NAME "media_kit_libs_linux")
project(${PROJECT_NAME} LANGUAGES CXX)

if(MIMALLOC_USE_STATIC_LIBS)

  # We use the mimalloc's object file (mimalloc.o) & link the final executable with it.
  # This ensures that the standard malloc interface resolves to the mimalloc library.
  #
  # Refer to "Static Override" section in mimalloc's documentation:
  # https://github.com/microsoft/mimalloc#static-override
  function(download_and_verify url md5 locationForArchive)
    # Check if the archive exists.
    if(EXISTS "${locationForArchive}")
      file(MD5 "${locationForArchive}" ARCHIVE_MD5)

      # If MD5 doesn't match, delete the archive to download again.
      if(NOT md5 STREQUAL ARCHIVE_MD5)
        file(REMOVE "${locationForArchive}")
        message(STATUS "MD5 mismatch. File deleted.")
      endif()
    endif()

    # Download the archive if it doesn't exist.
    if(NOT EXISTS "${locationForArchive}")
      message(STATUS "Downloading archive from ${url}...")
      file(DOWNLOAD "${url}" "${locationForArchive}")
      message(STATUS "Downloaded archive to ${locationForArchive}.")

      # Verify MD5 of the newly downloaded file.
      file(MD5 "${locationForArchive}" ARCHIVE_MD5)

      if(md5 STREQUAL ARCHIVE_MD5)
        message(STATUS "${locationForArchive} Verification successful.")
      else()
        message(FATAL_ERROR "${locationForArchive} Integrity check failed, please try to rebuild project again.")
      endif()
    endif()
  endfunction()

  # ------------------------------------------------------------------------------
  set(MIMALLOC "mimalloc-2.1.2.tar.gz")

  set(MIMALLOC_URL "https://github.com/microsoft/mimalloc/archive/refs/tags/v2.1.2.tar.gz")
  set(MIMALLOC_MD5 "5179c8f5cf1237d2300e2d8559a7bc55")

  set(MIMALLOC_ARCHIVE "${CMAKE_BINARY_DIR}/${MIMALLOC}")
  set(MIMALLOC_SRC "${CMAKE_BINARY_DIR}/mimalloc")

  download_and_verify(
    ${MIMALLOC_URL}
    ${MIMALLOC_MD5}
    ${MIMALLOC_ARCHIVE}
  )

  function(check_directory_exists_and_not_empty dir result_var)
    # Check if the directory exists
    if(EXISTS "${dir}")
      # Check if the directory is not empty
      file(GLOB dir_contents "${dir}/*")

      if(dir_contents)
        set(${result_var} TRUE PARENT_SCOPE)
      else()
        set(${result_var} FALSE PARENT_SCOPE)
        message(STATUS "Directory ${dir} exists but is empty!")
      endif()
    else()
      set(${result_var} FALSE PARENT_SCOPE)
      message(STATUS "Directory ${dir} does not exist!")
    endif()
  endfunction()

  # Extract
  # https://stackoverflow.com/a/19859882/12825435
  set(MIMALLOC_LIB "${MIMALLOC_SRC}/out/release/mimalloc.o" CACHE INTERNAL "")

  check_directory_exists_and_not_empty(${MIMALLOC_SRC} MIMALLOC_VALID)

  if(NOT MIMALLOC_VALID)
    message(STATUS "Extracting ${MIMALLOC}...")
    make_directory("${MIMALLOC_SRC}")
    add_custom_command(
      OUTPUT ${MIMALLOC_LIB}
      COMMAND "${CMAKE_COMMAND}" -E tar xzf "${MIMALLOC_ARCHIVE}"

      # add_subdirectory() is too much work. Alternatively building it through command line.
      COMMAND "mkdir" "-p" "out/release"
      COMMAND "cd" "out/release"
      COMMAND "${CMAKE_COMMAND}" "../../mimalloc-2.1.2"
      COMMAND "make"
      WORKING_DIRECTORY "${MIMALLOC_SRC}"
    )
  endif()

  add_custom_target("MIMALLOC_TARGET" ALL DEPENDS ${MIMALLOC_LIB})

else()

  find_library(MIMALLOC_PATH "libmimalloc.so")
  if(MIMALLOC_PATH)
    set(MIMALLOC_LIB "${MIMALLOC_PATH}" CACHE INTERNAL "")
  endif()

endif()

unset(MIMALLOC_USE_STATIC_LIBS CACHE)

# ------------------------------------------------------------------------------
if(NOT LIBMPV_USE_SYSTEM_LIBS)
  if(FLUTTER_TARGET_PLATFORM STREQUAL "linux-arm64" OR (NOT FLUTTER_TARGET_PLATFORM AND CMAKE_SYSTEM_PROCESSOR STREQUAL "aarch64"))
    set(LIBMPV "libmpv-linux-aarch64.tar.xz")
    set(LIBMPV_SHA256 "9337280ab72a43927035bdcb63c6472dc8f2fea4386e458d5163d64f3089e033")
  else()
    set(LIBMPV "libmpv-linux-x86_64.tar.xz")
    set(LIBMPV_SHA256 "aa3a9dfa9fbc5b187f0acfa1cb822a502988d0ccd8f76f3dfbd8414481c98198")
  endif()

  # libmpv archive containing the pre-built shared library & headers.
  set(LIBMPV_URL "https://github.com/yakidango-official/libmpv-desktop-build/releases/download/20270102/${LIBMPV}")
  set(LIBMPV_ARCHIVE "${CMAKE_BINARY_DIR}/${LIBMPV}")
  set(LIBMPV_SRC "${CMAKE_BINARY_DIR}/libmpv")

  # Downloads only what is not there yet.
  file(DOWNLOAD "${LIBMPV_URL}" "${LIBMPV_ARCHIVE}" EXPECTED_HASH "SHA256=${LIBMPV_SHA256}")

  set(LIBMPV_EXTRACTED "")
  if(EXISTS "${LIBMPV_SRC}/SHA256")
    file(READ "${LIBMPV_SRC}/SHA256" LIBMPV_EXTRACTED)
  endif()
  if(NOT LIBMPV_EXTRACTED STREQUAL LIBMPV_SHA256)
    message(STATUS "Extracting ${LIBMPV}...")
    file(REMOVE_RECURSE "${LIBMPV_SRC}")
    file(MAKE_DIRECTORY "${LIBMPV_SRC}")
    execute_process(
      COMMAND "${CMAKE_COMMAND}" -E tar xf "${LIBMPV_ARCHIVE}"
      WORKING_DIRECTORY "${LIBMPV_SRC}"
      RESULT_VARIABLE LIBMPV_RESULT
    )
    if(NOT LIBMPV_RESULT EQUAL 0)
      message(FATAL_ERROR "${LIBMPV_ARCHIVE} could not be extracted.")
    endif()
    file(WRITE "${LIBMPV_SRC}/SHA256" "${LIBMPV_SHA256}")
  endif()

  # The other packages look for libmpv with pkg-config. What an earlier build found is not valid any more.
  set(ENV{PKG_CONFIG_PATH} "${LIBMPV_SRC}/lib/pkgconfig:$ENV{PKG_CONFIG_PATH}")
  unset(__pkg_config_checked_mpv CACHE)
  unset(pkgcfg_lib_mpv_mpv CACHE)

  # Their libraries are next to it in the bundle.
  set(CMAKE_BUILD_RPATH "$ORIGIN" PARENT_SCOPE)

  set(LIBMPV_BUNDLED_LIBRARIES "${LIBMPV_SRC}/lib/libmpv.so")
endif()

# ------------------------------------------------------------------------------
set(PLUGIN_NAME "media_kit_libs_linux_plugin")

add_library(
  ${PLUGIN_NAME} SHARED
  "media_kit_libs_linux_plugin.cc"
)

apply_standard_settings(${PLUGIN_NAME})
set_target_properties(${PLUGIN_NAME} PROPERTIES CXX_VISIBILITY_PRESET hidden)
target_compile_definitions(${PLUGIN_NAME} PRIVATE FLUTTER_PLUGIN_IMPL)

target_include_directories(
  ${PLUGIN_NAME} INTERFACE
  "${CMAKE_CURRENT_SOURCE_DIR}/include"
)

target_link_libraries(${PLUGIN_NAME} PRIVATE flutter)

if(NOT LIBMPV_USE_SYSTEM_LIBS)
  # The libraries libmpv needs belong to the system that runs the application, not to the one that builds it.
  target_link_options(${PLUGIN_NAME} INTERFACE "LINKER:--allow-shlib-undefined")
endif()

set(
  media_kit_libs_linux_bundled_libraries
  "${LIBMPV_BUNDLED_LIBRARIES}"
  PARENT_SCOPE
)
