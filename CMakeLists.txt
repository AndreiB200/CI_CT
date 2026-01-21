cmake_minimum_required(VERSION 3.10)

# Numele proiectului
project(CI_CT)

# Setăm standardul C++
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Spunem ce fișier să compileze și cum să se numească executabilul
add_executable(CI_CT main.cpp)