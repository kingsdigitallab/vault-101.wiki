# Config (Oct 2021)

* Ubuntu 21.04, 
* CUDA 11.0 (libcuda: a GPU user mode driver), 
* GPU Driver 460.91.03 (nvidia.ko: a kernel-mode driver)
* Python 3.7 / 2.7.18

# Test


```
# this will show the driver version
# NOTE: the CUDA version is the one supported by the driver, not the one installed!
nvidia-smi
```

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

# Re-install

## driver

```
sudo /usr/bin/nvidia-uninstall
sudo nvidia-installer --uninstall
sudo apt purge --remove "*nvidia*"
sudo apt autoremove
sudo apt autoclean
```

## cuda

```
sudo /usr/local/cuda-10.2/bin/cuda-uninstaller
sudo rm -rf /usr/local/cuda*
```


