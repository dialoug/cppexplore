# ------------------------------------------------------------
# cppexplore - 用于探索 C/C++ 语言特性的实验项目
# ------------------------------------------------------------
cmake_minimum_required(VERSION 3.15)

project(cppexplore
    VERSION 0.1.0
    DESCRIPTION "探索 C/C++ 语言特性与 OOP 底层原理"
    LANGUAGES C CXX)

# ---- 全局设置 ----
set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# 把可执行文件统一输出到 build/bin，避免散落各处
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/bin)

# ---- 编译警告（对 GCC/Clang 与 MSVC 分别处理）----
if(MSVC)
    add_compile_options(/W4)
else()
    add_compile_options(-Wall -Wextra)
endif()

# ------------------------------------------------------------
# 目标：用 C 模拟 C++ OOP 机制
# ------------------------------------------------------------
add_executable(oop_in_c oop_in_c.c)

# ------------------------------------------------------------
# 使用方式：
#   cmake -S . -B build
#   cmake --build build
#   ./build/bin/oop_in_c        (Windows 下为 oop_in_c.exe)
# ------------------------------------------------------------
