cmake_minimum_required(VERSION 3.10)
project(termux_native)

add_library(
    termux_native
    SHARED
    termux-bootstrap.c
)

find_library(log-lib log)

target_link_libraries(
    termux_native
    log-lib
)
