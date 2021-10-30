# Introduction
The code can be run in two modes. It can either be instantiated as an object in higher level designs (with the resulting parameters used for the design), or it can be run as a script, in which case the parameters and an html summary are the output. All the relevant code is contained within the characterisation.py file. This contains two objects

## ng_data
An object which loads the two spice raw files required and turns them into lists which the rest of the code can use for parameter extraction. It also has methods for returning the names of traces in the file, and outputting the data as a csv file if this is needed.

## MOS
The class which performs the characterisation and hold the resulting parameters.

# Running

# Output