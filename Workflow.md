## Steps in our generic workflow

 1. Take receipt of original images and verify that we have multiple good copies in multiple places.
 2. For each original image:

    a. Generate checksum and save in a file.

    b. Run jhove and get and save a text file containing its output.

    c. Generate a master TIFF file, using ```isaw.awib/scripts/make_master.py```.

    d. Generate a checksum and jhove file for the master TIFF.

