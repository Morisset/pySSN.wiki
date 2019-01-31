### RUN SYNTHESIS

Define for example test1_init.py (in this case we do NOT read any observed spectrum):

	spectr_obs = None
	limit_sp = (4000, 7000)
	lambda_pix = 0.1 
	fic_modele = 'liste_model_test1.dat' #
	fic_cosmetik = ''
	do_cosmetik = False
	phyat_file = 'liste_phyat_test1.dat'

From command line in a terminal, you can run this synthesis by:

`pySSN -f test1_init.py`