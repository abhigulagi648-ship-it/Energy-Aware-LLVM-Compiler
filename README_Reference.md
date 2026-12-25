# Energy-Aware Compiler Optimization Using Custom LLVM Passes

**Institution:** JSS Academy of Technical Education, Bengaluru  
**Department:** Computer Science and Engineering (CSE)  
**Subject:** OOPS in Java (2026–2027)  
**Guide:** Pradeep HK

## Team Members

| Sl. No. | Name | USN |
|---:|---|---|
| 1 | Abhishek | 1JS25CS002 |
| 2 | Ankit | 1JS25CS021 |
| 3 | Bhuvan KS | 1JS25CS034 |
| 4 | Bhuvan N | 1JS25CS035 |

## Project Overview

The Energy-Aware Compiler is implemented using custom LLVM passes to analyze LLVM Intermediate Representation (IR) and estimate the energy consumption of program instructions.

The project uses LLVM's New Pass Manager to create a custom analysis pass that identifies different instruction categories and calculates an estimated energy value.

The main objective is to understand how compiler optimization affects program instructions and their estimated energy consumption.

## Implemented Energy-Aware IR Analysis

The custom LLVM pass analyzes the following instruction categories:

| Instruction category | LLVM IR examples | Analysis |
|---|---|---|
| Arithmetic operations | `add`, `sub`, `mul`, `sdiv` | Counts arithmetic instructions |
| Memory operations | `load`, `store`, `alloca` | Counts memory instructions |
| Control operations | `br`, `switch`, `ret` | Counts control-flow instructions |
| Function operations | `call`, `invoke` | Identifies function calls |

### Original IR and Energy-Aware Equivalent

The following examples illustrate how LLVM IR instructions are classified by the analysis pass. They are not code transformations.

| Operation | Original LLVM IR | Energy-aware analysis |
|---|---|---|
| Addition | `%3 = add i32 %1, %2` | Arithmetic operation |
| Subtraction | `%3 = sub i32 %1, %2` | Arithmetic operation |
| Multiplication | `%3 = mul i32 %1, %2` | Arithmetic operation |
| Memory read | `%1 = load i32, ptr %p` | Memory operation |
| Memory write | `store i32 %1, ptr %p` | Memory operation |
| Branch | `br label %loop` | Control operation |

**Note:** The current verified implementation performs energy analysis and instruction counting. It does not yet demonstrate MBA obfuscation or equivalent IR rewriting.

## Project Structure

The following is a proposed README structure based on the project files and commands verified so far.

```text
EnergyAwareLLVM/
│
├── build/
│   └── EnergyAwarePass.so
│
├── benchmarks/
│   └── test.c
│
├── results/
│   ├── test.ll
│   ├── optimized.ll
│   ├── unoptimized.ll
│   └── energy_report.txt
│
├── src/
│   └── EnergyAwarePass.cpp
│
├── CMakeLists.txt
├── README.md
└── LICENSE
```

| File / Folder | Purpose |
|---|---|
| `src/` | Contains custom LLVM pass source code |
| `build/` | Contains compiled LLVM plugin |
| `benchmarks/` | Contains benchmark C programs |
| `results/` | Stores LLVM IR and energy reports |
| `CMakeLists.txt` | Configures the LLVM project build |
| `README.md` | Project documentation |
| `LICENSE` | Project license |

*Confirm the source filename and folder names against your actual repository before publishing.*

## Quick Start

**Requirements:**
- Ubuntu 24.04 / WSL 2
- LLVM 21
- Clang
- CMake
- Ninja build system

### 1. Install dependencies

```bash
sudo apt update
sudo apt install -y clang llvm llvm-dev cmake ninja-build
```

### 2. Navigate to the project

```bash
cd ~/EnergyAwareLLVM
```

### 3. Compile the benchmark

```bash
clang -O0 -S -emit-llvm \
benchmarks/test.c \
-o results/unoptimized.ll
```

### 4. Generate optimized LLVM IR

```bash
clang -O2 -S -emit-llvm \
benchmarks/test.c \
-o results/optimized.ll
```

### 5. Execute the custom LLVM pass

```bash
opt -load-pass-plugin ./build/EnergyAwarePass.so \
-passes=ealc \
-disable-output results/unoptimized.ll
```

Repeat for optimized IR:

```bash
opt -load-pass-plugin ./build/EnergyAwarePass.so \
-passes=ealc \
-disable-output results/optimized.ll
```

## Sample Output

The following is the actual output obtained from the successfully executed custom LLVM pass on `results/optimized.ll`.

```text
========================================
     ENERGY-AWARE LLVM CUSTOM PASS
========================================
Function Name       : main
Instruction Count   : 2
Arithmetic Ops      : 0
Memory Operations   : 0
Control Operations  : 0
Estimated Energy    : 2 units
========================================
```

### Output Explanation

| Metric | Description |
|---|---|
| Function Name | Name of the analyzed function |
| Instruction Count | Total instructions counted |
| Arithmetic Ops | Number of arithmetic instructions |
| Memory Operations | Number of memory instructions |
| Control Operations | Number of control instructions |
| Estimated Energy | Energy estimate calculated by the custom pass |

**Note:** Energy is represented in estimated units, not measured physical energy consumption.

## Documentation

| Document | Description |
|---|---|
| `README.md` | Project overview and setup instructions |
| `EnergyAwarePass.cpp` | Custom LLVM pass implementation |
| `CMakeLists.txt` | Build configuration |
| `benchmarks/test.c` | Benchmark source program |
| `results/` | Generated LLVM IR and analysis reports |
| Project Report (PDF) | Detailed project explanation |
| Project Presentation (PPT) | Project presentation slides |

## Project Objectives

1. Develop a custom energy-aware LLVM compiler pass.
2. Analyze LLVM Intermediate Representation.
3. Identify arithmetic, memory and control instructions.
4. Estimate energy consumption using an instruction-based model.
5. Compare optimized (`-O2`) and unoptimized (`-O0`) LLVM IR.
6. Understand the relationship between compiler optimization and estimated energy consumption.

## Implementation Status and Scope

The uploaded reference document describes an MBA obfuscation pass, while the current project output demonstrates an energy-analysis pass. This README describes the implementation that has been tested and does not claim that MBA obfuscation or equivalent IR rewriting is already implemented.
