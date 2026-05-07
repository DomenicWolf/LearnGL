cmake_minimum_required(VERSION 3.31)

project(Learning)


find_package(glfw3 3.3 REQUIRED)
find_package(OpenGL REQUIRED)






include_directories( SYSTEM ~/graphicsTest/dependencies/include/)

add_executable(Main src/main.cpp ~/graphicsTest/dependencies/src/glad.c)



target_link_libraries(Main glfw)
target_link_libraries(Main OpenGL::GL)
