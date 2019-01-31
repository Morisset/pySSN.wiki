### RUN SYNTHESIS

Define for example test1_init.py (the string "_init_" is mandatory). 
In this case we do NOT read any observed spectrum:

	spectr_obs = None
	limit_sp = (4000, 7000)
	lambda_pix = 0.1 
	fic_modele = 'liste_model_test1.dat' #
	fic_cosmetik = 'liste_cosmetic_test1.dat'
	do_cosmetik = True
	phyat_file = 'liste_phyat_test1.dat'

From command line in a terminal, you can run this synthesis by:

`pySSN -f test1_init.py`

The init file is optional. If not given, the program will first ask you for one.

You can also call pySSN from within a python session:

	from pyssn.qt.pyssn_qt import main_loc
	sp = main_loc('./test1_init.py')

You can interact with sp which is the object containing the synthesis.