cmake_minimum_required(VERSION 3.20)

project(krunk LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 23)  # compilier
set(CMAKE_CXX_STANDARD_REQUIRED ON) # Standard is required

add_executable(krunk src/main.cpp) # create executable
