# Config (Oct 2021)

* Ubuntu 18.04.5, 
* CUDA 11.2 (libcuda: a GPU user mode driver), 
* GPU Driver 460.91.03 (nvidia.ko: a kernel-mode driver)
* Python 3.7 / 2.7.17

# Test Cuda

`nvidia-smi`

Check CUDA version
`nvcc --version`

Check cudnn version:
`cat /usr/local/cuda/include/cudnn.h | grep CUDNN_MAJOR -A 2`

# Dependency chain

## ML Frameworks -> CUDA

[PyTorch](https://pytorch.org/get-started/locally/) 1.8.2 (LTS) to 1.9.1: CUDA 10.2 / 11.1

[TensorFlow](https://www.tensorflow.org/install/source#gpu) 2.5-6: CUDA 11.2 -> cuDNN 8.1

## [CUDA -> Driver](https://docs.nvidia.com/deploy/cuda-compatibility/#use-the-right-compat-package)

CUDA 11 requires Driver 450+

## [CUDA -> cuDNN](https://docs.nvidia.com/deeplearning/cudnn/support-matrix/index.html)



# TODO

Upgrade OS
