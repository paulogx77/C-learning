cmake_minimum_required(VERSION 4.2)
project(c_learning C)

set(CMAKE_C_STANDARD 11)

add_executable(c_learning main.c
        celsius_f.c
        celsius_f2.c)
