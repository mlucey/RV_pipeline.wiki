Welcome to the RV_pipeline wiki!

Each script has definitions and paths you need to change at the top to match your directory structure and data.

If you need to rebin the the templates so that they have the same resolution and wavelength dispersion as the data run newtemplates.py

If you are doing Halpha analysis use the halpha branch of this repository, else, use the master branch.

Run fxcor_new.py. 

Then run rvcorrect.py. 

After running rvcorrect, make sure you perform rvcorrect in pyraf as shown at the top of rvcorrect.py script. 

Now run sun_rvs.py

Do this sequence for each observational run

Once you've done all this for each run, run makingcatalog.py


