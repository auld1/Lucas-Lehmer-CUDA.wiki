Welcome to the Lucas-Lehmer-CUDA wiki!

This project is centered around implementing the Lucas Lehmer primality test on Nvidia GPUs, and comparing the results to other established papers.

# Considerations and Optimizations
* Changing CUDA block size for each invocation of the kernel (powers of 2 greater than 32)
* Caching memory (cudaMalloc and cudaFree get expensive after many invocations)
* Different fft multiplication approaches (double precision, number theoretic transform)
* Add/Subtract/Carry optimizations (none considered so far)
* Does it scale with multiple GPUs?