# How findr Works

#### sample.cfg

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

#### run_findr.py

Necessary library and python script imports:
- sys
- json
- os
- multiprocessing
- ConfigParser
- astropy.io.fits
- findr_lib

1. If the files does not exists.
      - Gets the path and cfg file name from passed args
      - Reads config_vals into findr_lib from file name
2. If no .json and .tsv file
      - Gets files in dir if they are .fits
      - Gets fieldnames from first fits file
      - Setups multiprocessing pool
      - Asynchronously gathers metadata
      - Generates tsv of metadata
      - Makes dictionary from list of all metadata
      - Creates json from list of metadata if config is set to allow
3. If .json and .tsv files exists
      - Reads in data from .json files
4. Sorts metadata into dictionary of lists based on VIMTYPE
5. Removes science files from metadata dictionary if AOLOOPST is OPEN
6. Runs darkmaster
7. Runs subtractAndCenter
8. TODO Klip-reduce
9. Returns a dictionary of lists of good filenames sorted by type

#### findr_lib.py

Necessary library imports:
- os: path, system
- csv
- json
- numpy
- datetime
- time
- astropy.io,fits



