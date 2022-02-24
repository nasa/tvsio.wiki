Welcome to the TVSIO app wiki. This page is under construction

# About TVSIO
Trick Variable Sever Input Output or TVS_IO (sometimes referred to as TVS-IO or TVSIO) is a group of NASA Core Flight System (cFS) to Trick Simulation interface software packages which integrate with the cFS System and/or the Trick Simulation Environment. This software allows bidirectional communication and translation between simulation variables and Flight Software (FSW) messages.

# Theory of Operation
It is highly recommended for users to take the [Trick tutorial](https://nasa.github.io/trick/tutorial/Tutorial) and [CFS 101 tutorial](https://github.com/nasa/CFS-101) prior to digging into TVSIO. Pay special attention to the [Trick Variable Server](https://nasa.github.io/trick/documentation/simulation_capabilities/Variable-Server) and the cFS Software Bus topics.

TVS_IO supports mapping between complex (composite) data type instances in CFS, to members of an arbitrary number of instances of Trick simulation data types. The user will capture this mapping in a Trick Variable Mapping (TVM) file, which is a JSON object file with some required and optional key-value pairs. The use of TVM files permits the application to stay generic, allowing developers to reuse and reconfigure TVS_IO by only modifying input files. One or more TVM files are ingested by a python script ([TVM Compiler](#trick-variable-mapping-compiler) or tvmc.py), which generates code to marshal and un-marshal data for transport between CFS and Trick. The data is transferred in CFS using the CFS Software Bus Network and CCSDS message format; a connection is made with the Trick Variable Server to write the data to Trick.

How TVSIO works, trick variable server info, software bus info
![tvsio_app_diagram](images/tvsio_app_diagram.png)
# Trick Variable Mapping Compiler
- TVMC info 
- How to run, inputs/outputs, command line args
- tvs_io_generated files description

### TVM files
See [Trick Variable Mapping Definition](Trick-Variable-Mapping-Definition.md) for descriptions of tvm files

# Configure and Build
How to configure
- Update trick server and port
- where to put files for make

# Examples
- [TVS-IO Demo](https://github.com/nasa/tvsio-demo) for a running CFS project that uses TVS-IO to communicate with two sims
- Build and run unit tests
