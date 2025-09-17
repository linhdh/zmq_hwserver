cmake_minimum_required(VERSION 4.0)
project(hwserver)

set(CMAKE_CXX_STANDARD 17)

add_executable(hwserver main.cpp)

target_link_libraries(hwserver zmq)
