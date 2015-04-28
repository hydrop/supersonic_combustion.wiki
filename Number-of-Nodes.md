# `block`
A `block` should be processed by one SM. To make it done properly, size of all variables treated in one CUDA block should be smaller than size of register and shared memory of the device. 

2^8 nodes * 1 double (=8 byte) * 2~4 variables per kernel <= 16 kB (shared memory) or 64 kB (register of 1.3)

Therefore, 512 nodes in one `block` is recommended for efficient programming. Always be careful whether memory usage is full or not. Also, making one kernel as small as possible is important.

Additionally, for coalesced memory access, it is good to set number of nodes to be power of 2 and greater than 32.

# `domain`
A 'domain' should be able to loaded into device global memory. Size of global memory ranges 0.5~2 GB, and number of variables that should be used in one time step is often bigger than 128. 

\# variables * \# nodes * variable size <= global memory 

2^7 * 2^20 * 2^3 <= 2^30

For safe usage, 0.5 ~ 1 M nodes in one `domain` is recommended.
