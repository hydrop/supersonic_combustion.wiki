Welcome to the supersonic_combustion wiki!

1. Simulation case information

    All configurations in `settings.info` or user-specified file will be used as a reference for information required to run a simulation case. This information can be accessed via `SupersonicCombustion::Case::info` variable, which is included from Boost property tree library.

2. Data containers

    This program allocates memory for calculation data space. All those data will be packed in a `case` class instance. `case` object contains one or more `domain`s, and `domain` contains several `block`s. In aspect of parallelism, `domain` is related with MPI and CUDA grid, and 'block' is related with CUDA block. one node is capable of one thread in principle. `block` contains chosen physical quantities, such as density, velocity and energy. Those quantities will be freely modified by programmer. There is only one instance of `case` in one execution, while many `domain` and `block` can exist. Dimension information of `domain` and `block` can be found in `case` and `domain` class, respectively. `block` should be small enough so that one `block` can be calculated at once by one SM. Maximum(and hopefully minimum) of 512=2^9 nodes in one `block` is recommended. In the same manner, `domain` should be small enough so that one `domain` can be loaded by one graphic card. Maximum of 1M=2^20 nodes is recommended. For calculation of these limits, refer to [[Number of Nodes]].

3. Geometry information

    Geometry information consists of two main data: coordinate and gradients.

4. Input/Output file

    This program imports or exports several files. These are configuration file, geometry file and result file. Configuration file is in ascii format, while geometry and result file are in binary format. Geometry file can be made by auxilary program, and result file can be converted into vtm format for post-process, e.g. readable from Paraview. 