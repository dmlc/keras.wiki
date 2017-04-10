# Installation

## 1  Install Keras with MXNet backend

`Warning` Keras with MXNet backend is still in experimental phase. You can view a list of known issues [here](https://github.com/dmlc/keras/issues).

Steps involved
1. Install Keras dependencies - Numpy, Nose, Tensorflow and Theano
2. Install Keras from source - [https://github.com/dmlc/keras](https://github.com/dmlc/keras)
3. Install MXNet from source - [https://github.com/dmlc/mxnet](https://github.com/dmlc/mxnet)

### 1.1  Install Keras Dependencies

```bash
    $ sudo pip install numpy
    $ sudo pip install nose
    $ sudo pip install nose-parameterized
    $ sudo pip install Theano
    $ sudo pip install tensorflow
```
### 1.2  Install Keras from source

```bash
    # Clone keras repo to ~/keras directory
    $ git clone https://github.com/dmlc/keras.git ~/keras --recursive
    # Install Keras
    $ cd ~/keras
    $ sudo python setup.py install
```

### 1.3  Install MXNet from source

`Note` You need to install MXNet from latest codebase to get Keras working with MXNet backend. 

Follow instructions from here to install MXNet from source - [http://mxnet.io/get_started/build_from_source.html](http://mxnet.io/get_started/build_from_source.html)

## 2  Step Configure Keras backend

You should set Keras backend to 'mxnet' to run your Keras code with MXNet backend. You can either set the environment variable or edit the keras config file.

Option 1 - Set environment variable

```bash
    $ export KERAS_BACKEND=mxnet
```
Option 2 - Edit keras config file

Open *~/.keras/keras.json* file and set *backend=mxnet*.

## 3  Validate installation

You can validate the installation by trying to import Keras in Python terminal and verifying that Keras is using *mxnet* backend.
 
```bash
    $ python
    >>> import keras as k
        Using mxnet backend
```