cmake_minimum_required(VERSION 3.15.0)
project (numeric-toolkit)

set(CMAKE_CXX_STANDARD            11)
set(CMAKE_BUILD_TYPE         Release)
set(CMAKE_CXX_FLAGS_RELEASE    "-O3")
set(ENABLE_MULTITHREADING         ON)
set(ENABLE_PYTHON                 ON)

set(PROJECT_SHORT_NAME "numtk")
add_subdirectory(numeric-toolkit)
add_subdirectory(tests)

if(ENABLE_PYTHON)
  set(PY_PROJECT_NAME "pynumtk")
  add_subdirectory(python)
endif()

include(CMakePackageConfigHelpers)
# generate the config file that is includes the exports
configure_package_config_file(${CMAKE_CURRENT_SOURCE_DIR}/cmake/numtkConfig.cmake.in
  "${CMAKE_CURRENT_BINARY_DIR}/numtkConfig.cmake"
  INSTALL_DESTINATION "share/cmake/numtk"
  NO_SET_AND_CHECK_MACRO
  NO_CHECK_REQUIRED_COMPONENTS_MACRO
)

# install the configuration file
install(FILES
  ${CMAKE_CURRENT_BINARY_DIR}/numtkConfig.cmake
  DESTINATION share/cmake/numtk
)