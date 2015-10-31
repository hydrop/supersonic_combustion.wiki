# Data containers

`vector` STL container is used for arrays representing a set of data field. Although it is not a best container, it is easy to read and understand, highly supported by many libraries, and guarantees acceptable performance. `stl::vector`, `boost::vector` and/or `thrust::vector` can be used interchangeably in each part of the program in the same manner. 
 
# Data hierachy

This program allocates memory on host and device for data in entire domain field. At first, on host, all those data will be packed in a `Case` class instance. `Case` object contains one or more `Domain`s. `Grid` is equivalent container on device. It may contain the same data with corresponding `Case` instance. `Grid` contains several `Block`s. 

In aspect of parallelism, `Domain` is related with MPI and CUDA grid, and 'block' is related with CUDA block. one node is capable of one thread in principle. `Domain` and `Grid` contains chosen physical quantities, such as density, velocity and energy. Those quantities will be freely modified by programming user. There is only one instance of `Case` in one execution, while many `Domain` and `Grid` can exist. `Block` should be small enough so that one `Block` can be calculated at once by one SM. Maximum(and hopefully minimum) of 512=2^9 nodes in one `Block` is recommended. In the same manner, `Grid` should be small enough so that one `Grid` can be loaded by one graphic card. Maximum of 1M=2^20 nodes is recommended. For calculation of these limits, refer to [[Number of Nodes]].
