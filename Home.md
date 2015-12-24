# StreamOCL Wiki

The goal of this wiki is to provide users with information about each of the functions, structures, and enumerations utilized within the the StreamOCL library. Please select from the list below to be redirected to appropriate documentation.

---

##### Table of Contents:
- [[Library Purpose|Home#library-purpose]]
- [[How to use the Library|How-to-Use-the-Library]]
- [[Function Descriptions|Function-Descriptions]]
- [[Enumeration Definitions|Enum-Definitions]]
- [[Structure Definitions|Struct-Definitions]]
- [[Quick OpenCL Runtime Description|OpenCL-Description]]
- [[Compilation|Compiling-the-Library]]
- [[FAQ and Common Errors|FAQ-and-Errors]]

----

### Library Purpose
The StreamOCL Library was designed to simplify the initialization of OpenCL Devices without the tedious overhead of the OpenCL C API. The StreamOCL Library additionally manages resource allocation done within OpenCL within a C++ interface to properly manage resources when they enter and leave scope dynamically. The StreamOCL Library also provides a simple interface for adding parameter arguments for OpenCL Kernel files to handle reading and writing of data streams to OpenCL Devices.
A secondary function of StreamOCL is to provide quick device query information. With two lines of code, StreamOCL provides an extremely informative list of available OpenCL Devices and Platforms on any computer utilizing only the OpenCL API functions.