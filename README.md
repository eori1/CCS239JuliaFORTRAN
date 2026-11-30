# CCS239: Julia vs. FORTRAN

A side-by-side comparison of **FORTRAN** and **Julia** for **CCS 239**, demonstrating key differences in language design, execution models (AOT vs. JIT), memory management, recursion, and polymorphism through three paired scientific-computing programs.

## Purpose

This repository explores how a classic compiled numerical language (**FORTRAN**) and a modern dynamic scientific language (**Julia**) approach the same computational problems:

| # | Program | FORTRAN (`FORTRAN/`) | Julia (`Julia/`) | Concepts Compared |
|---|---------|----------------------|------------------|-------------------|
| 1 | **Matrix Multiplication** | `program1_matmul.f90` | `program1_matmul.jl` | Column-major cache-friendly loops, AOT compilation vs. LLVM JIT (TTFX vs. steady-state), manual `allocate`/`deallocate` vs. garbage collection, array bounds checking |
| 2 | **Bisection Root-Finding** | `program2_bisection.f90` | `program2_bisection.jl` | Iterative (Fortran 77 workaround) & explicit `RECURSIVE`/`RESULT` syntax vs. native recursion and first-class functions |
| 3 | **Polymorphism & Dispatch** | `program3_dispatch.f90` | `program3_dispatch.jl` | Static compile-time `INTERFACE` overloading vs. dynamic multiple dispatch with abstract-type fallbacks (`Real`) |

## Repository Structure

```text
.
├── FORTRAN/
│   ├── program1_matmul.f90
│   ├── program2_bisection.f90
│   └── program3_dispatch.f90
├── Julia/
│   ├── program1_matmul.jl
│   ├── program2_bisection.jl
│   └── program3_dispatch.jl
└── README.md
```

## Dependencies

No third-party libraries or external packages are required—all programs rely strictly on each language's standard runtime/library (`iso_fortran_env` in FORTRAN; Base library in Julia).

1. **GNU Fortran (`gfortran`)** — GCC Fortran compiler with Fortran 2008 support (e.g., via [WinLibs](https://winlibs.com/) / MSYS2 on Windows, or `gcc-fortran` / `gfortran` on Linux/macOS).
   - Verify installation:
     ```powershell
     gfortran --version
     ```
2. **Julia (1.x)** — Official Julia runtime ([julialang.org](https://julialang.org/downloads/) or via `winget install Julialang.Julia` on Windows).
   - Verify installation:
     ```powershell
     julia --version
     ```

## How to Run

Run all commands below from the repository root.

### FORTRAN (Compile & Run)

```powershell
# Program 1: Matrix Multiplication Benchmark
gfortran -O3 FORTRAN\program1_matmul.f90 -o FORTRAN\program1_matmul.exe
.\FORTRAN\program1_matmul.exe

# Program 2: Bisection Root-Finding
gfortran -O3 FORTRAN\program2_bisection.f90 -o FORTRAN\program2_bisection.exe
.\FORTRAN\program2_bisection.exe

# Program 3: Static Polymorphism (Interface Overloading)
gfortran -O3 FORTRAN\program3_dispatch.f90 -o FORTRAN\program3_dispatch.exe
.\FORTRAN\program3_dispatch.exe
```

### Julia (Run)

```powershell
# Program 1: Matrix Multiplication Benchmark
julia Julia\program1_matmul.jl

# Program 2: Bisection Root-Finding
julia Julia\program2_bisection.jl

# Program 3: Multiple Dispatch
julia Julia\program3_dispatch.jl
```
