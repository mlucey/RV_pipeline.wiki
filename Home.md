Welcome to the RV_pipeline wiki!

If you need to rebin the the templates so that they have the same resolution and wavelength dispersion as the data run newtemplates.py

Then you can run fxcor_new.py (you'll have to change the templates and how you want to deal with the halpha). 

Then run rvcorrect.py. 

If you want to do halpha analysis:
you can now run halpha.py and then halpharvcorrect.py

After running either of the rvcorrect

Now run sun_rvs.py


