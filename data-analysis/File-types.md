You might stumble on a variety of file-types in our lab. Those can be

##### BrainVisionRecorder `.vhdr`

BVR data was recorded with BrainVisionRecorder, and is actually a ,multi-file type, consisting of three files of identical name ending in `.vhdr`, `.vmrk`  and `.eeg`. The `.eeg` contains the raw data in binary format, the vmrk the marker timestamps and the vhdr header information, e.h. channel names and sampling rate. Within .vmrk and .vhdr, there is a reference to the other files. Depending on how you load the files, a mismatch can cause troubles, like loading the wrong `.eeg` file.

BVR files are recognized by almost all EEG/MEG toolboxes, e.g. MNE or fieldtrip. It even made it into the BIDS standard: https://pressrelease.brainproducts.com/bids/    

Many of our studies from around 2016 on use this format.

##### BCI2000 `.dat`
    
The fileformat for data recorder with BCI2000, a brain-computer-interface. There is a loader for matlab, and it is also supported by fieldtrip. The file itself consists of a structure with fields depending on the specific setup of the BCI2000 programm being used; and the raw data as a matrix.

Most of our studies before 2016 use this format.

##### UKT Toolbox `.mat`

This is a unique dataformat used only within this lab, and which can only be loaded into Matlab. It contains the whole object which was used to record the data and run the experiment, and therefore requires the source-code of this object to be actually able to load it. [^see]

Most of our TMS studies before 2019 use this format.


##### XDF `.xdf`

Most of our studies from 2018 on use this format. It is the only format that natively supports multi-modal data recording, e.g. EEG and Respiration and pupilometry and etc. and we can combined multiple manufacturers within one file. It is a binary format, and can be loaded into Matlab [^xdfmatlab] or Python [^xdfpy] directly. There is also a command line tool we wrote to inspect a file for content [^xdfliesl].


[^see]: <https://github.com/translationalneurosurgery/load-tms-toolbox>
[^xdfmatlab]: https://github.com/xdf-modules/xdf-Matlab
[^xdfpy]: https://github.com/xdf-modules/xdf-python
[^xdfliesl]: https://github.com/pyreiz/pyliesl