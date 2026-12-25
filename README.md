# Energy-Aware Compiler Optimization Using Custom LLVM Passes

A Compiler Design academic project that builds a custom LLVM New Pass Manager plugin. The current implementation analyzes LLVM Intermediate Representation (IR), counts selected instructions, assigns illustrative relative cost weights, and prints a per-function estimated-cost report.

> **Implementation scope:** The included pass is currently **analysis-only**. It does not rewrite LLVM IR, perform CSE/DCE/strength reduction, collect execution profiles, or measure physical energy in joules or watts. The optimization and profiling stages shown in the presentation are proposed extensions, not functionality claimed by this code.

## Academic information

- **University:** Visvesvaraya Technological University (VTU), Belagavi
- **Institution:** JSS Academy of Technical Education, Bengaluru
- **Department:** Computer Science and Engineering
- **Subject:** Compiler Design
- **Project guide:** Dr. Pradeep H K
- **Academic year:** 2026–2027

### Team members

| Name | USN |
|---|---|
| Abhishek | 1JS25CS002 |
| Ankit | 1JS25CS021 |
| Bhuvan KS | 1JS25CS034 |
| Bhuvan N | 1JS25CS035 |

## What the current pass does

1. Loads LLVM IR produced by Clang.
2. Visits instructions in each function.
3. Assigns illustrative relative weights to selected arithmetic and memory instructions.
4. Counts selected instructions and sums their weights.
5. Prints a report to LLVM's diagnostic output stream.

### Illustrative relative cost model

| LLVM instruction category | Relative weight |
|---|---:|
| Addition / subtraction | 1 |
| Multiplication | 3 |
| Division | 8 |
| Load | 5 |
| Store | 6 |
| Other instructions | 0 in this simple model |

The model is:

```text
Estimated Cost = Σ (Instruction Count × Instruction Weight)
```

These are **relative cost units**, not calibrated physical energy measurements. Actual energy depends on the target processor, memory hierarchy, execution frequency, compiler settings, input data, and measurement method.

## Technology stack

- LLVM / Clang 21.x (developed and tested with LLVM 21.1.8)
- C++17
- LLVM New Pass Manager
- CMake 3.20+
- Ninja
- Ubuntu 26.04 through WSL 2 (development environment)

## Repository structure

```text
Energy-Aware-LLVM-Compiler/
├── .gitignore
├── README.md
├── LICENSE
├── CMakeLists.txt
├── src/
│   └── EnergyAwarePass.cpp
├── tests/
│   └── test.c
├── scripts/
│   └── build_and_run.sh
├── results/
│   └── .gitkeep
└── docs/
    ├── PROJECT_REPORT.md
    ├── README.md
    ├── reports/
    │   ├── Submitted_Project_Report.docx
    │   ├── VTU_Lab_Report.pdf / .docx
    │   ├── Project_Report.pdf / .docx
    │   └── additional report versions
    ├── presentation/
    │   ├── Project_Presentation.pdf
    │   └── Project_Slides_Original.pdf
    ├── guides/
    │   ├── LLVM_Implementation_Guide.pdf
    │   └── LLVM_Implementation_Guide_Original.pdf
    └── references/
        ├── Sample_VTU_Report_Format.pdf
        └── Sample_Lab_Report_Reference.pdf
```

The `docs/` directory retains the supplied project report, generated report versions, presentation, implementation guide, and report-format references. See [`docs/README.md`](docs/README.md) for the document index.

## Build and run (Ubuntu / WSL 2)

### 1. Install prerequisites

Use an LLVM 21 toolchain. On Ubuntu, package availability and package version can vary by distribution; verify the installed LLVM version before building.

```bash
sudo apt update
sudo apt install -y clang llvm llvm-dev cmake ninja-build build-essential
```

Check versions:

```bash
llvm-config --version
clang --version
cmake --version
ninja --version
opt --version
```

### 2. Build the LLVM pass plugin

Run from the repository root:

```bash
cmake -S . -B build -G Ninja \
  -DLLVM_DIR="$(llvm-config --cmakedir)"
cmake --build build
```

The expected plugin path on Linux is:

```text
build/EnergyAwarePass.so
```

### 3. Generate LLVM IR

```bash
mkdir -p results
clang -O0 -S -emit-llvm tests/test.c -o results/unoptimized.ll
clang -O2 -S -emit-llvm tests/test.c -o results/optimized.ll
```

### 4. Run the custom pass

```bash
opt -load-pass-plugin ./build/EnergyAwarePass.so \
  -passes='function(energy-aware)' \
  -disable-output results/unoptimized.ll
```

Run it on the optimized IR too:

```bash
opt -load-pass-plugin ./build/EnergyAwarePass.so \
  -passes='function(energy-aware)' \
  -disable-output results/optimized.ll
```

### 5. Run the complete helper script

```bash
chmod +x scripts/build_and_run.sh
./scripts/build_and_run.sh
```

The script builds the plugin, generates `-O0` and `-O2` IR, runs the pass on both, and stores reports and an IR diff under `results/`.

## Understanding the output

- **Function Name:** function currently being analyzed.
- **Total Instructions:** all LLVM IR instructions visited in that function.
- **Weighted Instructions:** instructions covered by the current cost table.
- **Instruction Analysis:** counts of addition, subtraction, multiplication, division, load, and store operations.
- **Estimated Energy Cost:** sum of the relative weights for the selected instructions.

Exact values depend on the generated LLVM IR and compiler version/flags.

## Implementation status

| Feature | Status |
|---|---|
| LLVM New Pass Manager plugin registration | Implemented |
| Function-level IR traversal | Implemented |
| Selected arithmetic and memory instruction classification | Implemented |
| Illustrative instruction weights | Implemented |
| Per-function estimated-cost report | Implemented |
| Execution profiling / hot-region detection | Future work |
| Automatic IR transformations (CSE, DCE, strength reduction) | Future work |
| Physical hardware energy measurement | Future work |

## `.gitignore` policy

Generated build folders, compiler outputs, LLVM IR/bitcode, logs, IDE settings, temporary files, and local environment files are excluded from Git. The source code, scripts, tests, documentation, and reports remain tracked. Generated experiment outputs can be recreated by running the helper script.

## Future enhancements

- Add automated tests for more LLVM instruction types and multiple functions.
- Calibrate instruction costs for specific target hardware.
- Incorporate profile data and execution frequencies.
- Prototype correctness-preserving transformations as a separate transformation pass.
- Compare runtime, code size, instruction counts, and measured energy on documented hardware.

## License

See [LICENSE](LICENSE).
