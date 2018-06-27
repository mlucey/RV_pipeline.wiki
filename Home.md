Welcome to the RV_pipeline wiki!

If you need to rebin the the templates so that they have the same resolution and wavelength dispersion as the data run newtemplates.py

Then you can run fxcor_new.py (you'll have to change the templates and how you want to deal with the halpha). 

Then run rvcorrect.py. 

If you want to do halpha analysis:
you can now run halphafxcor.py and then halpharvcorrect.py

After running either of the rvcorrects, make sure you perform rvcorrect in pyraf as shown at the top of the python files. 

Now run sun_rvs.py

Do this sequence for each observational run

Once you've done all this for each run, run makingcatalog.py


