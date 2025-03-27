## make sure CXX/CUDA compilers are correct
Make sure CXX/CUDA compilers are correct! (`/usr3/micromamba/envs/cuvs-25.04-20250228/bin/x86_64-conda-linux-gnu-c++` instead of `/usr3/micromamba/envs/cuvs-25.02-20250110/bin/x86_64-conda-linux-gnu-c++`)
```
(cuvs-25.04-20250228) jiangyinzuo@kiwi:/usr3/jiangyinzuo_data/cuvs$ ./build.sh tests
Building for the architecture of the GPU in the system...
-- The CXX compiler identification is GNU 11.4.0
-- The CUDA compiler identification is NVIDIA 11.8.89 with host compiler GNU 11.4.0
-- Detecting CXX compiler ABI info
-- Detecting CXX compiler ABI info - done
-- Check for working CXX compiler: /usr3/micromamba/envs/cuvs-25.04-20250228/bin/x86_64-conda-linux-gnu-c++ - skipped
-- Detecting CXX compile features
-- Detecting CXX compile features - done
-- Detecting CUDA compiler ABI info
-- Detecting CUDA compiler ABI info - done
-- Check for working CUDA compiler: /usr3/micromamba/envs/cuvs-25.04-20250228/bin/nvcc - skipped
-- Detecting CUDA compile features
-- Detecting CUDA compile features - done
-- Using auto detection of gpu-archs: 80
-- Project CUVS is building for CUDA architectures:
  80-real
-- Found CUDAToolkit: /usr/local/cuda-11.8/targets/x86_64-linux/include (found version "11.8.89")
-- Performing Test CMAKE_HAVE_LIBC_PTHREAD
-- Performing Test CMAKE_HAVE_LIBC_PTHREAD - Failed
-- Check if compiler accepts -pthread
-- Check if compiler accepts -pthread - yes
-- Found Threads: TRUE
-- Found OpenMP_CXX: -fopenmp (found version "4.5")
-- Found OpenMP_CUDA: -fopenmp (found version "4.5")
-- Found OpenMP: TRUE (found version "4.5")
-- CPM: Adding package raft@25.02.00 (branch-25.02)
```

## symbol lockup error

```
./gtests/NEIGHBORS_ANN_MY_ANNS_V1_GEMM_PRECOMPUTE_NORM_TEST
./gtests/NEIGHBORS_ANN_MY_ANNS_V1_GEMM_PRECOMPUTE_NORM_TEST: symbol lookup error: /usr3/micromamba/envs/cuvs-25.04-20250228/lib/libcuvs.so: undefined symbol: _ZN4cuvs9neighbors10my_anns_v16searchERKN4raft9resourcesERKNS1_13search_paramsERKNS1_5indexIajEENSt12experimental6mdspanIKaNSD_7extentsIlJLm18446744073709551615ELm18446744073709551615EEEENSD_12layout_rightENS2_20host_device_accessorINSD_16default_accessorISF_EELNS2_11memory_typeE2EEEEENSE_IjSH_SI_NSJ_INSK_IjEELSM_2EEEEENSE_IfSH_SI_NSJ_INSK_IfEELSM_2EEEEERKNS0_9filtering11base_filterE
```

solution: run `ninja install`