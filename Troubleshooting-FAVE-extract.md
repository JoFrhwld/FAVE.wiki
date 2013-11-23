## Windows

### libiomp5md.dll or mk2iomp5md.dll error using Enthought numpy

If you're using the Enthought Python distribution, it already comes with numpy. You may get an error like this when one of the FAVE-extract scripts try to import numpy:

`OMP: Error #15: Initializing mk2iomp5md.dll, but found libiomp5md.dll already initialized.`

This error is explained in more detail [here](http://osdir.com/ml/python-enthought-devel/2011-04/msg00152.html). To fix this issue, download the `rename_mkl.py` script provided in the link and run it on your `numpy` directory in your `Lib\site-packages` directory in your Python installation folder. For example, you can do this by opening a command prompt, navigating to the location where you saved `rename_mkl.py`, and typing

`python rename_mkl.py C:\Python27\Lib\site-packages\numpy`