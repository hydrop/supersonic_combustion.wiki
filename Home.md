Welcome to the supersonic_combustion wiki!

# [[Design decisions]]
    This page explains reasons for the design decisions made for building this program. Those may subject to change if better solution is found and it could be easily implemented.

# Simulation case information

    All configurations in `settings.info` or user-specified file will be used as a reference for information required to run a simulation case. This information can be accessed via `SupersonicCombustion::Case::info` variable, which is included from Boost property tree library.

# Geometry information

    Geometry information consists of two main data: coordinate and gradients.

# Input/Output file

    This program imports or exports several files. These are configuration file, geometry file and result file. Configuration file is in ascii format, while geometry and result file are in binary format. Geometry file can be made by auxilary program, and result file can be converted into vtm format for post-process, e.g. readable from Paraview. 