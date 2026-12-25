cmake_minimum_required(VERSION 3.20)

project(EnergyAwarePass LANGUAGES CXX)

# Minimum toolchain requirements for this project:
#   CMake 3.20
#   LLVM/Clang 21.x
#   C++17-capable compiler
#
# Configure with:
#   cmake -S . -B build -G Ninja -DLLVM_DIR="$(llvm-config --cmakedir)"
# Build with:
#   cmake --build build

find_package(LLVM 21 REQUIRED CONFIG)

message(STATUS "Found LLVM ${LLVM_PACKAGE_VERSION}")
message(STATUS "Using LLVMConfig.cmake in: ${LLVM_DIR}")

# LLVM include paths and compile definitions.
include_directories(SYSTEM ${LLVM_INCLUDE_DIRS})
add_definitions(${LLVM_DEFINITIONS})

# Update this source path if your pass source file is stored elsewhere.
add_library(EnergyAwarePass MODULE
    src/EnergyAwarePass.cpp
)

target_compile_features(EnergyAwarePass PRIVATE cxx_std_17)

# LLVM pass plugins should not have the usual 'lib' prefix.
set_target_properties(EnergyAwarePass PROPERTIES
    PREFIX ""
    OUTPUT_NAME "EnergyAwarePass"
)

# Link the LLVM components used by a New Pass Manager plugin.
llvm_map_components_to_libnames(LLVM_LIBS
    Core
    Passes
    Support
)
target_link_libraries(EnergyAwarePass PRIVATE ${LLVM_LIBS})
