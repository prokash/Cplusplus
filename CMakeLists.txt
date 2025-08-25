cmake_minimum_required(VERSION 4.0)
project(Cplusplus)

set(CMAKE_CXX_STANDARD 20)

#PS there are duplicate defines in concrete and Next2Concrete
# so comment out pairwise
add_executable(Cplusplus main.cpp
#        concrete.cpp
#        concrete.hpp
        Next2Concrete.cpp
        Next2Concrete.hpp)
