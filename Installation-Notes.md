PyHEADTAIL is written in C and Python.
Currently, PyHEADTAIL is compatible with Python v3.6.

Installation for Users
----------------------

For using PyHEADTAIL without modifying the source code,
we recommend to install the latest version via PyPI:

    $ pip install PyHEADTAIL

Installation for Developers
---------------------------

For developers of PyHEADTAIL, we recommend to install a stand-alone
package from the source code using git. For GPU usage, the developer
version is required (the Makefile is included in the source code
version only).

We recommend to use the Anaconda package manager to simplify installing.
You can obtain it from [anaconda.org](anaconda.com/download/#linux).

Installation of PyHEADTAIL on linux (having git installed)
is straight forward.

Clone the repository in a local folder:

    $ git clone https://github.com/PyCOMPLETE/PyHEADTAIL

Go to the folder and run the installation script:

    $ cd PyHEADTAIL

    $ make

And there you go, start using PyHEADTAIL!

    $ cd ..

    $ ipython

    ...

    In [1]: import PyHEADTAIL

    PyHEADTAIL 1.12.4

For a single installation of PyHEADTAIL we recommend to add
the PyHEADTAIL path to your `PYTHONPATH` environment variable.

Installation on MacOS with Anaconda
-----------------------------------

After cloning the repository and creating a python 3 Anaconda 
environment, one needs additional packages to be able to compile
the code. The following set of commands might work:

    $ conda install clang clangdev libclang clangxx clang_osx-64 
    $ conda install gfortran_osx-64 libgfortran
    $ conda activate <MY_PYTHON3_ENV>
    $ pip install cython h5py
    $ cd PyHEADTAIL
    $ make
    $ pip install -e.
