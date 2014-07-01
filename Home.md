Atlas Conversion Scripts
========================

Introduction
-------------
This repository contains some scripts to help converting a 3D volume texture into a WebGL compatible 2D atlas.

Scripts
--------
The scripts are dependant on the input volume data type.
*	[Converting a PNG image folder](convertingPNG)
*	[Converting a DICOM image folder](convertingDICOM)
*	[Converting a RAW image folder](convertingRAW)
*	[Converting a NRRD file](convertingNRRD)
*	[Converting your own data type](convertingMyData)

Output
------
For each conversion an atlas at full resolution is created. As 2D texture memory is limited in GPUs, the script will also generate scaled versions of the atlas when possible, with resolutions of _8192x8192_, _4096x4096_, _2048x2048_ and _1024x1024_. If the Scipy library is installed it will also generate a gradient atlas at those resolutions. 

Visualization
-------------
You can interactively visualize the generated atlas with a WebGL compatible browser using the Volume Rendering component of the X3DOM framework. A brief overview of how to create a basic volume rendering scene using the created atlas can be found [here](Visualization).
