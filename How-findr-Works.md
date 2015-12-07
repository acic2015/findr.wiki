# How findr Works

##### sample.cfg

The sample.cfg file defines all the variables used in run_findr.py and findr_lib (variables are in _italics_):
Jared Males's bitbucket url: <https://bitbucket.org/jaredmales/acic/src>
- _max_processes_: max number of workers that can be ran simultaneously (defined as 2)
- _fileshifts_: used for centering the images; references file_shifts.txt provided by Jared Males 
- _darkmaster_path_: path to darkmaster.cpp located in Jared Males's bitbucket
- _darksub_path_: path to darksub.cpp located in Jared Males's bitbucket
- _fitscent_path_: path to fitscent.cpp located in Jared Males's bitbucket
- _outputfname_: 
- _masterdark_filename_:  
- _darknorms_filename_:  
- _darklist_filename_: 
- _smooth_window_: 
- _science_norms_: 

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



