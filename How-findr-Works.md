# How findr Works

##### sample.cfg

The sample.cfg file defines all the variables used in run_findr.py and findr_lib (variables are in _italics_):
Jared Males's bitbucket url: <https://bitbucket.org/jaredmales/acic/src>
- _max_processes_: max number of workers that can be ran simultaneously (defined as 2)
- _fileshifts_: used for centering the images; defined as file_shifts.txt provided by Jared 
- _darkmaster_path_: path to darkmaster.cpp located in Jared Males's bitbucket
- _darksub_path_: path to darksub.cpp located in Jared's bitbucket
- _fitscent_path_: path to fitscent.cpp located in Jared's bitbucket
- _outputfname_: the name of the .json and .tsv files created by run_findr.py (defined as metadata)
- _masterdark_filename_: defined as masterdark.fits (the average of all the dark images in darks.list) generated from running darkmaster.cpp from Jared's bitbucket
- _darknorms_filename_: defined as norm.dat (file containing median pixel intensity across the dark images) generated from running darkmaster.cpp
- _darklist_filename_: defined as darks.list (list of all the dark images passed into darkmaster.cpp) generated from running darkmaster.cpp
- _smooth_window_: the number of images to normalize in each iteration (defined as 20)
- _science_norms_: defined as all_sci_median_norms.dat (contains the normalization of the science images)

##### run_findr.py

Necessary library and python script imports:
- sys
- json
- os
- multiprocessing
- ConfigParser
- astropy.io.fits
- findr_lib

##### findr_lib.py

Necessary library imports:
- os: path, system
- csv
- json
- numpy
- datetime
- time
- astropy.io,fits



