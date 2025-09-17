# CMakeList.txt : CMake project for Kremmie, include source and define
# project specific logic here.
#

# Add source to this project's executable.
add_executable (Kremmie "Kremmie.cpp" "Kremmie.h")

if (CMAKE_VERSION VERSION_GREATER 3.12)
  set_property(TARGET Kremmie PROPERTY CXX_STANDARD 20)
endif()

# TODO: Add tests and install targets if needed.
