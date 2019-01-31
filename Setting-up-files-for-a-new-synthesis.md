INSTALLATION OF PYSSN (DO IT ONLY ONCE)
======


1. Install the last version (development one) of PyNeb by `pip install -U git+https://github.com/Morisset/PyNeb_devel.git`. You will need the Chianti database installed (`http://www.chiantidatabase.org/download/CHIANTI_8.0.6_data.tar.gz`) and the environment variable XUVTOP pointing to it.
1. Install the distribution by `pip install -U git+https://github.com/Morisset/pySSN.git`
1. Download the data file (107Mo) from http://132.248.3.66/~morisset/data.tgz
1. Uncompress it somewhere, e.g. /user/myname/pySSN_data/
1. Link this directory with the main program: `pySSN_link2data /user/myname/pySSN_data/data`
1. Compile the fortran program: `pySSN_compile --compiler=gfortran`