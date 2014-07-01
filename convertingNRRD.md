Converting a NRRD file
=======================
The `convertNRRD.py` script allows you to convert a NRRD file into an atlas. It does not search recursively for several NRRD files. 

Required packages
-----------------
The script requires the following python packages:
- [PIL](http://www.pythonware.com/products/pil)
- [pynrrd](https://pypi.python.org/pypi/pynrrd)
- [NumPy](http://numpy.scipy.org)
- [ndimage, misc](http://scipy.org) from SciPy library

Usage
------
The script takes two input arguments. The `<InputFile>` containing the volume data .nrrd file and the `<OutputFile>` name where the atlas will be stored. In case the output path does not exists, it will be created. 

	python convertDICOM.py <InputFile> <OutputFileName>
