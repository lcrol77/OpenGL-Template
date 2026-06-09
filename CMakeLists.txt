cmake_minimum_required(VERSION 3.30)
project(helloworldOpenGL)

set(CMAKE_CXX_STANDARD 20)

add_executable(helloworldOpenGL main.cpp glad.c)

target_include_directories(helloworldOpenGL PRIVATE
    include
    libs/glfw/include
)

target_link_libraries(helloworldOpenGL PRIVATE
    ${CMAKE_SOURCE_DIR}/libs/glfw/lib-mingw-w64/libglfw3.a
    opengl32
)
