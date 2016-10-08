Converting a PNG image folder
=============================
The `convertPNG.py` script allows you to convert a set of PNG images into an atlas. It does not search recursively for the images, so the input folder must contain only the images to be converted on the first level.

Required packages
-----------------
The script requires the following python packages:
- [PIL](http://www.pythonware.com/products/pil)

Optionally, to also generate a gradient atlas:
- [NumPy](http://numpy.scipy.org)
- [ndimage, misc](http://scipy.org) from SciPy library
- [Dask](http://dask.pydata.org)
- [h5py](http://www.h5py.org/)

Usage
-----
The script takes two input arguments. The `<InputFolder>` with the images to be converted and the `<OutputFileName>` where the atlas will be stored.

    python convertPNG.py <InputFolder> <OutputFileName>

In addition, the script accepts two more optional arguments to assist with the resize of the input images, before computing the atlas. This is only needed to make calculations faster or for machines which do not have enough memory.

    python convertPNG.py <InputFolder> <OutputFileName> [width] [height]
