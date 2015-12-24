### StreamOCL Compilation
This wiki page is aimed at helping users understand the compilation of the OpenCL Library as well as how they can utilize it in their own applications.

Table of Contents
- [[Compiling StreamOCL|Compiling-the-Library#compiling-streamocl]]
- [[Common Errors|Compiling-the-Library#common-errors]]

---

#### Compiling StreamOCL
The StreamOCL repository contains a makefile that will compile the library into a build/ directory within the repository. However, it is unlikely that this makefile will function for all users, as it relies heavily on the location of OpenCL libraries. This page will describe how to modify the makefile so that the library will compile on your own machine.

There are 3 key variables for modifying the makefile to ensure compilation on your machine. The first of which is the Parameter specified on line 13: OPENCL_LIB_NAME. If your library name is something different than libOpenCL.a, libOpenCL.so, libOpenCL.so.1, etc., simply replace this parameter with the required name. You do not need to include the lib- prefix or the extension (.a, .so, .so.1, etc.).

The next important variable is the one labelled on line 10: OPENCL_INCLUDE_PATH. This variable specifies the path to the CL/Cl.h header file on a users computer. Note that the source code uses the CL/cl.h header, so the OPENCL_INCLUDE_PATH should point to the CL folder that contains cl.h, as opposed to cl.h itself. In most cases, this is an include/ folder within the OpenCL installation.

The final key variable is a path to the actual OpenCL library, the variable specified on line 7: OPENCL_LIB_PATH. This variable specifies the path to the libOpenCL.so variable on your computer. Redirect this variable to the location of your OpenCL library installation.

Once these parameters are properly set, the code should compile by running make within the repository. 

---

#### Common Errors

A common error with StreamOCL occurs when running applications that use OpenCL. The program will compile fine, but when it is executed, an error will warn the user that the specified library files can not be found. to avoid this error, the LD_LIBRARY_PATH environment variable must also be set to the location of the libOpenCL.so file. Alternatively, all installed openCL library files can be copied into the default library folder on your computer. This is typically /usr/lib/ for most linux machines. This will allow the linker to find the necessary libraries.