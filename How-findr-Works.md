# How findr Works

##### sample.cfg

The sample.cfg file defines all the variables used in run_findr.py and findr_lib:
- _max_processes_
- _fileshifts_
- _darkmaster_path_
- _darksub_path_
- _fitscent_path_
- _outputfname_
- _masterdark_filename_ 
- _darknorms_filename_
- _darklist_filename_
- _smooth_window_
- _science_norms_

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



