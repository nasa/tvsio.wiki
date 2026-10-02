The Trick Variable Mapping Compiler (TVMC) is a python program that parses `JSON` formatted .tvm definition files to generate C code. This generated C code completes the TVSIO CFS app.

# Running TVMC Manually

```shell
python3 tvmc.py TVM_FILE1 [TVM_FILE2 ... ] --output DIRECTORY
```

## Options
- -o, --output *DIRECTORY*
   - Output directory for generated code files
- list of .tvm files


## Output
TVMC outputs a C code file and header generated from the tvm files.

- outputDirectory/tvs_io_generated.c
- outputDirectory/tvs_io_generated.h

# Adding TVMC to CFS makefile
Included with TVS_IO is a file named `CMakeList.txt`. Once the TVS_IO app is properly added to the CFS build process like any other CFS app, the `CMakeLists.txt` in combination with the user-provided `<target_defs>/tvsio_config.cmake` configuration is that should be needed. See the [tvsio-demo](https://github.com/nasa/tvsio-demo) project for an example of TVS_IO added to a CFS mission.