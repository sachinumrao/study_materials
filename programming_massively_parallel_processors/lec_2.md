# Lecture-2

- **Course Book:** Programming Massively Paralle Processors: Hands-On Approach
- **Reading:** Chapter-2

## Data Parallel Programming

### Types of Parallelism

- Task Parallelism
  - Different ops performed on same or different data
  - small variety of tasks running wiht modest parallelism
- Data Parallelism
  - Same ops on different data
  - Massive amount of data and massive parallelism
  - More suitable for gpus

### Vector Addition

- Sequential program will sum each index of two vectors one by one by a for loop
- In parallel computation, we can pass each index to separate alu and they get added in parallel

### System Organization and Memory Management

- Cpu (host) has access to main memory
- GPU (device) has access to GPU memory
- For computation to run on GPU, we need to copy data from main memory to gpu memory (often slow process)
![Memory Management](./assets/lec-2/memory_management.jpg)

### Cuda memory management - Grid Organization

![Grid Organization](./assets/lec-2/grid_orgainzation.jpg)

1. Memory Allocation on device:

```c
cudaError_t cudaMalloc(void **devPtr, size_t size)
// devPtr: pointer to pointer to allocated device memory
// size: requested allocation size in bytes
// cudaError_t : error code
```

2. Copy to gpu memory

```c
cudaError_t cudaMemcpy(void *dst, const void *src, size_t count, enum cudaMemcpyKind kind)
// dst: destination memory address
// src: source memory address
// count: size in byte to copy
// kind: type of transfer
    // - cudaMemcpyHostToHost
    // - cudaMemcpyHostToDevice
    // - cudaMemcpyDeviceToHost
    //  -cudaMemcpyDevcieToDevice

```

3. Run the computation on GPU

- We can launch as many thread as element in vector, each thread can sum respective elements
- How threads in a GPU are organized?
  - an array of gpu threads is called a "Grid"
  - threads are grouped in "thread block", bunch of thread blocks form a Grid
  - threads in same block can collaborate better
  - when we launch a grid, we decide how many blocks and how many threads per block we want
  - threads in same grid execute same fucntion known as "Kernel"
  - grid is launched by calling a kerenl with config containing blocks and threads per block info
  - threads need to distinguish themselves from other threads
    - `gridDim.x`   : number of blocks in our grid
    - `blockIdx.x`  : what is position of block in grid
    - `blockDim.x`  : num threads in block
    - `threadIdx.x` : position of thread in block

```c
const unsigned int numThreadsPerBlock = 512; // prefer to be multiple of 32, but less than what is specified for hardware
const unsigned int numBlocks = N / 512;
// if N is not multiple of 512, we should take ceiling, it will launch some extra threads
const unsigned int numBlocks = (N + 512 - 1)/ 512; // this expression will give ceiling
vecadd_kernel<<< numBlocks, numThreadsPerBlock >>>(x_d, y_d, z_d, N);
// configuration is put within <<< >>>

// define gpu kernel with __global__ 

__global__ void vecadd_kernel(float *x, float *y, float *z){
    unsigned int i = blockDim.x * blockIdx.x + threadIdx.x;
    if (i < N) {
        z[i] = x[i] + y[i]; // each thread executes same code but for their own value of index i
    }
    // this is single program multiple data (SPMD)
}

```

4. Copy results from GPU to host

- Same as step-2 but with kind = `cudaMemcpyDeviceToHost`

5. Deallocate memory

```c
cudaError_t cudaFree(void *devPtr)
// devPtr: pointer to device memory to free
```

### Comiling the code

```bash
nvcc vecadd.cu -o vecadd
```

![Cuda code compilation](./assets/lec-2/cuda_compilation.jpg)

### Function declarations

| Keyword       | Callable from    | Executed on |
|---------------|------------------|-------------|
|\_\_host\_\_   | Host             | Host        |
|\_\_global\_\_ | Host (or Device) | Device      |
|\_\_device\_\_ | Device           | Device      |

- If nothing is defined, it is treated as host
- if we do \_\_host\_\_ \_\_device\_\_ in front of a function then it is compiled for both cpu and gpu
- It is useful to abstract out complex calculations and be able to run in both cpu and gpu
- By default, kernel calls are asynchronous i.e. after calling gpu kernel cpu moves on to next line of code.
- To make cpu wa it, we use `cudaDeviceSynchronize()`

### Handling cuda error

```c
cudaError_t err = cudaDeviceSynchronize(); // all cuda functions return cudaError_t 
if (err = cudaSuccess){
    // error handling code
}
```
