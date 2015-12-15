#### findr_prepare_example.cfg

The findr_prepare_example.cfg file defines all the variables used in findr_prepare.py and findr_lib.py (variables are in **bold**) (programs/files provided Jared Males in _italics_; the programs are located in Jared's bitbucket):

- **max_processes**: max number of workers that can be ran simultaneously (defined as 2)
- **fileshifts**: used for centering the images; defined as _file_shifts.txt_ provided by Jared
      - _file_shifts.txt_: coordinates for the images 
- **darkmaster_path**: path to _darkmaster.cpp_
      - _darkmaster.cpp_: combines the dark images into a master dark image
- **darksub_path**: path to _darksub.cpp_
      - _darksub.cpp_: subtracts the master dark from a science image
- **fitscent_path**: path to _fitscent.cpp_
      - _fitscent.cpp_: centers an image based on coordinates (_file_shifts.txt_)
- **klipreduce_path**: path to _klipReduce.cpp_
      - _klipReduce.cpp_: performs calculations for astrological reduction images
- **outputfname**: the name of the .json and .tsv files created by run_findr.py (defined as metadata)
- **masterdark_filename**: defined as masterdark.fits (the average of all the dark images in darks.list) generated from running _darkmaster.cpp_
- **darknorms_filename**: defined as norm.dat (file containing median pixel intensity across the dark images) generated from running _darkmaster.cpp_
- **darklist_filename**: defined as darks.list (list of all the dark images passed into _darkmaster.cpp_)
- **smooth_window**: the number of images to normalize in each iteration (defined as 1)
- **science_norms**: defined as all_sci_median_norms.dat (contains the normalization of the science images)
- **fullimage_size**: full image size (defined as 512)

Reference: Jared Males's bitbucket url: <https://bitbucket.org/jaredmales/acic/src>

#### findr_prepare.py

findr_prepare.py processes the FITS images.

###### Inputs: 
- klipReduce path (usually just 'klipReduce', a prefix for the run, and a configList or resume options.)
- findr config file

###### Outputs:
- Centered dark subtracted images
- Confirmation.norms (used to confirm the centered dark subtracted images)
- Log files (.tsv and .json)

###### Process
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
6. Gets science image norms
7. Generates master dark
8. Sorts norms
9. Runs subtractAndCenter
10. Prints failure summary
11. Returns a dictionary of lists of good filenames sorted by type

#### findr_lib.py

findr_lib.py defines all the functions needed to run findr_prepare.py.

###### Functions
1. **get_metadata_and_sort**
      - Gets all the metadata from the fits file hdulist and removes the comment field
2. **make_tsv**
      - Creates a file called metadata.tsv for the output
      - Sets up the writer, header fields, and delimiter
      - Writes the headers to the file
3. **build_json**
      - Builds json file of metadata not sorted by VIMTYPE
4. **sort_dic**
      - Sorts total_dic into dictionary by VIMTYPE
5. **clean_dic**
      - Searches dictionary
      - Stores and returns the names of good files
6. **writeListCfg**
      - Writes out a config file from a list
7. **writeDictCfg**
      - Writes out a config file from a dictionary
8. **runDarkmaster**
      - Writes dark images to config file
      - Fills out required parameters
      - Fills out bottom/top normalization coordinates, if present
      - Fills out height/width of the centered normalization region (overrides normalization coordinates), if present 
      - Adds median options, if present
      - Builds and calls darkmaster command
9. **prependToFilename**
      - Prepends text to filename
10. **spawnDsubCmd**
      - Spawns a darksub command
11. **spawnCentCmd**
      - Spawns a fitscent command
12. **loadShifts**
      - Loads shift file
13. **calc_cma**
      - Calculates the centered moving average of the norm values for the image data set's top and bottom amplifiers
14. **shift_cma**
      - Adjusts the science smoothed norm values based on the norm values of the dark images.
15. **runProcess**
      - Runs a process
16. **subtractAndCenter**
      - Centers and subtracts the masterdark from each science image
17. **getSciNorms**
      - Normalizes the science images
18. **normSort**
      - Sorts the normalized science images

#### findr_reduce.py

Performs calculations for astrological reduction images.

###### Inputs:
- list of config files
- list of respective output files

###### Outputs:
- list of respective output files (updated)
- Log files (alltasks.log, completetasks.log, and failedtasks.log)
