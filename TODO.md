# MATLAB/CUDA to C++ Porting Plan for Hurricane

This document outlines the tasks required to port the `Hurricane` MATLAB project and its associated CUDA kernels to a self-contained C++ workflow.

## Phase 1: Foundational Analysis & Project Setup

- [ ] **Analyze MATLAB Codebase:** Thoroughly review the entire MATLAB `.m` and `.mlx` codebase to understand the high-level logic, data structures, and the overall workflow. Document the purpose of each major script and function.
    - [ ] `Hurricane.m`: Main entry point or core class.
    - [ ] `Perfect_storm.m`: Likely a primary simulation or analysis script.
    - [ ] `da_storm.m`: Data analysis or storm-related processing.
    - [ ] `hurricane_functions/`: Document each utility function's role.
- [ ] **Analyze CUDA/MEX Interface:** Examine the `.cu` files and the corresponding `.mexw64` wrappers to understand what data is passed between MATLAB and the GPU, and what computations are being performed.
- [ ] **Set up C++ Project Structure:**
    - [ ] Initialize a new C++ project repository.
    - [ ] Implement a robust build system using `CMake`. The `CMakeLists.txt` should be configured to handle CUDA compilation (`.cu` files) and link against necessary C++ libraries.
- [ ] **Identify C++ Library Equivalents:** Research and select C++ libraries to replace MATLAB's built-in functionality.
    - [ ] **Numerical Arrays & Matrices:** Replace MATLAB matrices with a library like `Eigen` or `Armadillo`. `Eigen` is a strong candidate due to its header-only nature and performance.
    - [ ] **Data Handling:** For `.mat` file I/O, find a C++ library that can read/write MATLAB MAT files (e.g., `matio`). The long-term goal should be to migrate to an open standard like HDF5 or CSV.
    - [ ] **Plotting/Visualization:** MATLAB's plotting will need to be replaced. Options include `matplotlib-cpp` (a wrapper around Python's matplotlib) or a pure C++ library like `Gnuplot-cpp` or `SciPlot`. For a fully integrated solution, a GUI toolkit like `Qt` with its charting module could be used.
    - [ ] **Signal/Image Processing:** Identify any signal or image processing toolbox functions used in MATLAB and find equivalents in libraries like `OpenCV` or `ITK`.

## Phase 2: Porting and Integrating CUDA Kernels

- [ ] **Decouple CUDA from MEX:** Isolate the raw CUDA kernels (`.cu` files) from their MATLAB MEX wrapper code.
- [ ] **Create C++ Headers for CUDA Kernels:** Write C++ header files (`.h` or `.hpp`) that declare functions to launch the CUDA kernels. These headers will provide a clean C++ API for the GPU-accelerated code.
- [ ] **Write C++ Data Marshalling Code:** Create C++ functions that can prepare data (e.g., from `Eigen` matrices) and pass it to the CUDA kernels, then retrieve the results. This replaces the MEX interface.
- [ ] **Test CUDA Kernels in Isolation:** Build small C++ test applications to verify that the CUDA kernels can be called from C++ and produce the expected output, independent of the MATLAB code.

## Phase 3: Porting MATLAB Scripts and Functions to C++

- [ ] **Translate Data Structures:** Convert MATLAB `structs` and `cells` into C++ `structs` or `classes`.
- [ ] **Port `hurricane_functions/`:** Go through each `.m` file in the `hurricane_functions` directory and translate it into an equivalent C++ function.
    - [ ] Start with functions that have no other dependencies.
    - [ ] Progress to functions that rely on already-ported code.
    - [ ] Pay close attention to matrix operations and replace them with their `Eigen` (or chosen library) equivalents.
- [ ] **Port Core Logic:**
    - [ ] Translate `da_storm.m`.
    - [ ] Translate `Perfect_storm.m`.
    - [ ] Translate the main `Hurricane.m`. This will likely become the central C++ class or set of functions that orchestrates the entire workflow.

## Phase 4: Application Development

- [ ] **Develop a C++ Command-Line Interface (CLI):** Create a main C++ entry point (`main.cpp`) that allows users to run the Hurricane analysis from the command line.
    - [ ] Use a dedicated CLI library like `CLI11` or `argparse.hpp` to handle command-line arguments (e.g., for input files, parameters).
- [ ] **Replicate Top-Level Scripts:** Ensure the C++ executable can replicate the functionality of the main MATLAB scripts (`Perfect_storm.m`, etc.).

## Phase 5: Verification, Testing, and Finalization

- [ ] **Create a Validation Test Suite:** Develop a suite of tests that run the original MATLAB code and the new C++ code with the same input data.
    - [ ] Write scripts to compare the output files (e.g., CSV, binary data) to ensure numerical results are identical or within an acceptable tolerance.
- [ ] **Implement C++ Unit Tests:** Use a testing framework like `GTest` or `Catch2` to write unit tests for individual C++ functions and classes. This will ensure the long-term maintainability of the new codebase.
- [ ] **Benchmark Performance:** Compare the execution time of the C++ application against the original MATLAB/CUDA version to validate performance goals.
- [ ] **Documentation:**
    - [ ] Write a new `README.md` for the C++ project detailing how to build, install, and run the application.
    - [ ] Add Doxygen-style comments to the C++ code for automatic API documentation generation.
- [ ] **Packaging:** Create an installation package or script that simplifies deployment for end-users.
