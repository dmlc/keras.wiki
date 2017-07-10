# 1       Install Keras with MXNet backend

`Warning` Keras with MXNet backend is still in experimental Alpha phase. You can view the detailed list of known issues and unsupported functionalities in the release notes [here](https://github.com/dmlc/keras/releases/tag/alpha).

Steps involved
1. Install Keras dependencies - Numpy, Nose, TensorFlow and Theano (TensorFlow and Theano are required for running tests)
2. Install CUDA and cuDNN - This is required only if you are installing on a GPU machine.
3. Install Keras from source - [https://github.com/dmlc/keras](https://github.com/dmlc/keras)
4. Install MXNet from source - [https://github.com/dmlc/mxnet](https://github.com/dmlc/mxnet)

`Note:` The following installation instructions are tested on Ubuntu 14.04/16.04 and Mac OS EL Capitan and Sierra.

## 1.1       Install Keras Dependencies

You need to install *pip* if not already installed. Then, follow the below installation commands to install Keras dependencies.

```bash
    $ pip install numpy
    $ pip install nose
    $ pip install nose-parameterized
    $ pip install Theano

    # Refer https://www.tensorflow.org/install/ for more detailed Tensorflow installation instructions. 
    $ pip install tensorflow  # For CPU machines
OR
    $ pip install tensorflow-gpu # For GPU machines
```
## 1.2       Install CUDA and cuDNN

Install the following NVIDIA libraries to setup with GPU support:

1. Install CUDA 8.0 following the NVIDIA's [installation guide](http://docs.nvidia.com/cuda/cuda-installation-guide-linux/).
2. Install cuDNN 5 for CUDA 8.0 following the NVIDIA's [installation guide](https://developer.nvidia.com/cudnn). You may need to register with NVIDIA for downloading the cuDNN library.

**Note:** Make sure to add CUDA install path to `LD_LIBRARY_PATH`.

Example - *export LD_LIBRARY_PATH=/usr/local/cuda/lib64/:$LD_LIBRARY_PATH*
 
## 1.3       Install Keras from source

```bash
    # Clone keras repo to ~/keras directory
    $ git clone https://github.com/dmlc/keras.git ~/keras --recursive
    # Install Keras
    $ cd ~/keras
    $ sudo python setup.py install
```

## 1.4       Install MXNet from source

`Note` You need to install MXNet from *latest source code* to get Keras working with MXNet backend.

Go to MXNet [Installation guide](http://mxnet.io/get_started/install.html), choose "Linux or MacOS", choose "Python", choose "CPU or GPU", choose "Build from Source" and follow the installation guide to build and install MXNet with Python bindings.

# 2       Configure Keras backend

You should set Keras backend to 'mxnet' to run your Keras code with MXNet backend. You can either set the environment variable or edit the keras config file.

`Option 1` Set the environment variable

```bash
    $ export KERAS_BACKEND=mxnet
```

`Option 2` Edit the keras config file

Open "*~/.keras/keras.json*" file and set "*backend=mxnet*".

# 3       Validate the Installation

You can validate the installation by trying to import Keras in Python terminal and verifying that Keras is using *mxnet* backend.
 
```bash
    $ python
    >>> import keras as k
        Using mxnet backend
```