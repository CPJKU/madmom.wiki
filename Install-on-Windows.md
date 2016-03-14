# Windows installation

Windows is not officially supported, since we can't test installations automatically.
This might change as soon as TravisCI (https://travis-ci.org) add supports for Windows.

## Installation from package

Up until now, the only successful installation path is installing from source.

## Installation from source

To install from source, follow these steps:

* Install the latest Visual C++, found in Visual Studio Community 2015
* Install Python (https://www.python.org/downloads/windows/)
* Upgrade `pip` 
* Install numpy, scipy and cython from Pythonlibs (http://www.lfd.uci.edu/~gohlke/pythonlibs/) via `pip install <package.whl>`
* Set `VS90COMNTOOLS=C:\Program Files (x86)\Microsoft Visual Studio 14.0\Common7\Tools`
* Follow the madmom "install from source" instructions and chose the `python setup.py develop --user` variant