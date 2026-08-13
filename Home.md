# Performance

* [Time](https://hyoklee.github.io/h5py/benchmarks/time/)
* [Speed](https://hyoklee.github.io/h5py/benchmarks/speed/)

# Set up conda
1. Install miniconda3 on mconda3.
2. Add both **mconda3** and **mconda3\condabin** into your PATH.

# Building on Windows
1. D:\mconda3\condabin\conda info --envs
2. D:\mconda3\condabin\conda activate base
3. Add hdf5.dll location into your PATH. set PATH=%PATH%;D:\h5\bin
4. Add hdf5.h location into your INCLUDE. set INCLUDE=%INCLUDE%;D:\h5\include
5. Add hdf5.lib location to your LIB. set LIB=%LIB%;D:\h5\lib

## Example of hdf5.dll error
```
(base) D:\h5py>python setup.py build
running build
running build_py
running build_ext
Loading library to get build settings and version: hdf5.dll
error: Unable to load dependency HDF5, make sure HDF5 is installed properly
error: [WinError 126] The specified module could not be found

(base) D:\h5py>SET PATH=%PATH%;d:\h5\bin
```

# Test
```
(base) D:\mconda3>python
Python 3.7.7 (default, May  6 2020, 11:45:54) [MSC v.1916 64 bit (AMD64)] :: Anaconda, Inc. on win32
Type "help", "copyright", "credits" or "license" for more information.
>>>import h5py
>>>h5py.run_tests()
```
