pySSN requieres python 2.7 (python 3 not supported yet) and decent versions of numpy, matplotlib, scipy

It also requires PyNeb if you want to have reddening correction. [PyNeb site](https://github.com/Morisset/PyNeb_devel)

pySSN is using Qt4, Qt5 is still not supported.

PYTHON SETUP
======

If you want to run pySSN in a separate python installation 
(because you will need python 2.7 and QT4 and you do not want to change your actual 
python environment), you can just create a new environment using:

`conda create -n env_pySSN python=2.7 numpy scipy matplotlib pyqt=4`

Then swich to this envirponment:

`source activate env_pySSN`

Install pyneb:

`pip install pyneb` 