Welcome to the TVSIO app wiki. This page is under construction

# About TVSIO
Trick Variable Sever Input Output or TVS_IO (sometimes referred to as TVS-IO or TVSIO) is a group of NASA Core Flight System (cFS) to Trick Simulation interface software packages which integrate with the cFS System and/or the Trick Simulation Environment. This software allows bidirectional communication and translation between simulation variables and Flight Software (FSW) messages.

# Theory of Operation
It is highly recommended for users to take the [Trick tutorial](https://nasa.github.io/trick/tutorial/Tutorial) and [CFS 101 tutorial](https://github.com/nasa/CFS-101) prior to digging into TVSIO. Pay special attention to the [Trick Variable Server](https://nasa.github.io/trick/documentation/simulation_capabilities/Variable-Server) and the cFS Software Bus topics.

TVS_IO supports mapping between complex (composite) data type instances in CFS, to members of an arbitrary number of instances of Trick simulation data types. The user will capture this mapping in a Trick Variable Mapping (TVM) file, which is a JSON object file with some required and optional key-value pairs. The use of TVM files permits the application to stay generic, allowing developers to reuse and reconfigure TVS_IO by only modifying input files. One or more TVM files are ingested by a python script ([TVM Compiler](#trick-variable-mapping-compiler) or tvmc.py), which generates code to marshal and un-marshal data for transport between CFS and Trick. The data is transferred in CFS using the CFS Software Bus Network and CCSDS message format; a connection is made with the Trick Variable Server to write the data to Trick.

## A Quick Note About Data, Rates and How TVSIO works
In its current implementation, TVSIO uses malloc to allocate memory for data buffers and is not initializing the data. It is up to the user to make sure that data received by TVSIO from CFS or from Trick (and then sent the other direction), is not garbage. This behavior will be improved in the future. Note that data is sent by TVSIO if it has first received something to send. In theory garbage should not get sent by TVSIO, even for the first message. 

For processing data from Trick to CFS (flowDirection 1): TVSIO spawns a child task to read from trick. This task continually attempts to read from the Trick Variable Server if the connection is available. If the connection is closed, it will attempt to reconnect every 3 seconds. Currently TVSIO uses the Trick Variable Server default data rate of 10 Hz

For processing data from CFS to Trick (flowDirection 2): TVSIO runs at 10 Hz and will read all messages destined for Trick in a single cycle. The data is packed in an individual buffer for each MID, and sent to the trick variable server as each is read. In other words, all data destined for Trick is processed in a single 10hz frame, but Trick will receive it in multiple packets as they are sent/processed. 

![tvsio_app_diagram](images/tvsio_app_diagram.png)
# Trick Variable Mapping Compiler
[Trick Variable Mapping Compiler](https://github.com/nasa/tvsio/wiki/Trick-Variable-Mapping-Compiler)

### TVM files
See [Trick Variable Mapping Definition](https://github.com/nasa/tvsio/wiki/Trick-Variable-Mapping-Definition) for descriptions of tvm files

# Configure and Build
How to configure
- Update trick server and port
- where to put files for make

# Examples
- [TVS-IO Demo](https://github.com/nasa/tvsio-demo) for a running CFS project that uses TVS-IO to communicate with two sims
- Build and run unit tests
