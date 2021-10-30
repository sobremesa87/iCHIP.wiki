Results from the scripts will be obtained most easily, and the results will be of better quality, if the simulations used to produced the input data are formatted correctly. As mentioned in the introduction, the scripts are no process specific, but were originally tested using the open source skywater process [1]. This section therefore describes how to run simulations using this process that can in turn be used by the scripts for Inversion Co-efficient characterisation.

# Pre-requisites
Before running simulations, it is necessary to install the skywater PDK and tools. This is most easily done from Open PDKs[2]. Open PDKs supports several simulators, here we use xschem. Instructions on installing xschem using Open PDKs is here - https://www.youtube.com/watch?v=KgBLByOkJxA.

# Testbenches
The testbenches used for the simulations are based on the test_nmos.sch file provided in the original skywater xschem install. This has been edited to limit it to the 1.8V devices (for simplicity), and the vds and vgs sweeps have been separated into different testbenches. This results in 4 testbenches:

char_schem_NMOS_vgs.sch <br />
char_schem_NMOS_vds.sch <br />
char_schem_PMOS_vgs.sch <br />
char_schem_PMOS_vds.sch <br />

These schematics are part of the repository and can be found in the [resources](https://github.com/sobremesa87/iCHIP/tree/main/src/iCHIP/resources) folder. Running each simulation in turn will output a raw file. The 2 raw files corresponding to a given transistor type comprise the input needed for the characterisation object.

# References
[1] https://github.com/google/skywater-pdk <br />
[2] http://opencircuitdesign.com/open_pdks/index.html