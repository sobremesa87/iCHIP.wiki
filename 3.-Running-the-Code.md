# Introduction
The code can be run in two modes. It can either be instantiated as an object in higher level designs (with the resulting parameters used for the design), or it can be run as a script, in which case the parameters and an html summary are the output. All the relevant code is contained within the characterisation.py file. This contains two objects:

## ng_data
An object which loads the two spice raw files required and turns them into lists which the rest of the code can use for parameter extraction. It also has methods for returning the names of traces in the file, and outputting the data as a csv file if this is needed.

## MOS
The class which performs the characterisation and hold the resulting parameters.

# Running the code
The characterisation.py file contains an "if (__name__ == '__main__'):" object which allows it to be run as a script. This is the best place to get started. If you have run simulations as described in this wiki and are using their raw files as output, you can set up this script quite easily using this code block:

    # Select the type you wish to characterise
    type = 'NMOS'   # NMOS or PMOS
    foundry = 'skywater'
    flavour = '_lvt'    # i.e. _lvt, _hvt, etc, etc. For the standard vt, use '

This allows you to select the device to be characterised (using "type" and "flavour"). "foundry" is a placeholder for cases where data beyond that for skywater is available, so that the user can choose between multiple technologies. With these variables selected, simply run the script.

# Output
The script has two outputs. One is a simple list of the extracted parameters. This is most useful when the code is used as an object in higher level code. The other output is an html file summarising the results. This has a summary sheet, and several other sheets showing graphs of the transistor performance. These graphs also show how the inversion co-efficient parameters are calculated - it is important to review this html file, since small errors or variations in the model can lead to significant mis-calculation of the parameters. In this case, adjustment of the code might be necessary to correctly extract the result. The current code has been set up to work well with the skywater models, but might need adjustment to work with other foundries.