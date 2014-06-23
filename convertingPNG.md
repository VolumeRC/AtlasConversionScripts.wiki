Converting a PNG image folder
=============================
The `convertPNG.py` script allows you to convert a set of PNG images into an atlas. It does not search recursively for the images, so the input folder must contain only the images to be converted on the first level.

Required packages
-----------------
The script requires the following python packages:
- [PIL](http://www.pythonware.com/products/pil)

Usage
-----
The script takes two input argments. The input folder with the images to be converted and the output file name where the atlas will be stored.

	python convertPNG.py <InputFolder> <OutputFileName>
