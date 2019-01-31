# DEFINING SOME CONDITIONS (IN EACH WORKING DIRECTORY)

From a working directory:

* Define the physical conditions (Te, Ne) by IP ranges in the `phy_cond.dat`. You can obtain an example by 

`pySSN_write_files -P`
* Define the ionic fraction. Examples can be obtained by 

`pySSN_write_files -I --Teff=50 --logU=-2 --B=R`
where Teff is in 25, 50, 75, 100, 150, 300, logU in -1, -2, -3 and B (Bounded) in R or M60 (matter-bounded 60%). This creates for example a file named `50_-2_R_ionfrac.dat`.
* Define the elemental abundances. You can have an example with 

`pySSN_write_files -A` or `pySSN_write_files -D`. 
It creates a file named `abunds.dat` from Asplund 2009 data and Asplund data depleted following Jenkins 2014 respectively.
* Define the output conditions. An example is obtained with 

`pySSN_write_files -O ` which generates a file named `outputcond.dat`.
* All these commands can be done simultaneously: 

`pySSN_write_files -P -I -D -O --Teff=50 --logU=-2 --B=R`

# GENERATE THE `liste_phyat`, `liste_model` and `liste_cosmetik` FILES

`pySSN_phyat --abund_file=abunds.dat --ion_frac_file=50_-2_R_ionfrac.dat --phy_cond_file=phy_cond.dat --outputcond_file=outputcond.dat --phyat_file=liste_phyat_test1.dat [--pynebdatafiles=pynebatomicdata.dat] [--ion_only='C_II']`

The optional `pynebdatafiles` argument is a file containing the list of atomic data files to be used instead of the default ones.

Two files are created describing what has been done:
* `log.dat` : gives the list of the ions used for the collisionally excited lines by PyNeb, as well as the atomic configuration and the atomic data used. If an ion is finally not printed in the phyat file, this log tells why.
* `help.dat` : gives the physical conditions (Te and nH) used to compute the line emissivities.

`pySSN_model --abund_file=abunds.dat --ion_frac_file=50_-2_R_ionfrac.dat --phyat_file=liste_phyat_test1.dat --model_file=liste_model_test1.dat --norm_hbeta=10000 --ion_frac_min=0.0000000001`

`touch liste_cosmetik_test1.dat`