### How to Use StreamOCL
The purpose of this page is to describe the basic flow of utilizing the StreamOCL Library in an application.

StreamOCL can be used in two primary ways:
 - [[Using StreamOCL To Query Device Information|How-to-Use-the-Library#querying-device-information]]
 - [[Using StreamOCL as an OpenCL Interface|How-to-Use-the-Library#streamocl-as-an-opencl-interface]]

---

### Querying Device Information
StreamOCL provides powerful functions to detect and query information about available OpenCL devices and platforms. There are four important functions for querying information about openCL platforms and devices.

1. `queryPlatforms()` - This function will detect all available OpenCL platforms on the computer and display all pertinent information provided by OpenCL in a human readable format.
2. `queryDevices()` - This function will detect all available devices on the specified platformID. It will list all important parameters of the device including memory considerations and internal device architecture. This function relies on the platformID setting, and thus can only be called after `setPlatformID()` successfully specifies the platform. If you would like to query all devices without worrying about the platform, use the `queryAllDevices()` function.
3. `queryAllDevices()` - This function detects all available devices on all available platforms. It will then list all of the available devices and all pertinent information about them as well. No other functions need to be called before this one.
4. `queryMemoryInfo()` - This function provides important information about the specified device ID when relating to memory. This function provides a simpler output than that of `queryDevices()` and makes it easier to find the information developers are looking for. For this function to work, the platform and device ID must be set with `setPlatformID()` and `setDeviceID()` respectively.

There is an example available of utilizing the StreamOCL Library within the source file Example.cpp.

---

### StreamOCL as an OpenCL Interface
StreamOCL was written in a way to simply interface with the OpenCL 2.0 API. Using the StreamOCL library shortens the amount of code needed to get an OpenCL device up and running by a substantial amount.

There are a number of steps to utilizing StreamOCL in your application:

1. Firstly, OpenCL operates using platform and device IDs to establish which device your application will interface with. Before you complete anything, you must set the platform and device IDs utilizing StreamOCL's `setPlatformID()` and `setDeviceID()` functions. Please read up on these functions within the wiki to understand how to set platform and device IDs.

2. Next, OpenCL requires a source file for the function that will run on the OpenCL Device. Supply StreamOCL with the OpenCL Kernel file name and function name by calling the `setProgram()` function.

3. After the program is set, arguments for the OpenCL function need to be specified. For each argument of the OpenCL Function, call StreamOCL's `setKernelArgument()` function. There are a number of ways to set the kernel argument, including supplying an `OpenCL_Argument` parameter or supplying all of the different parameters to define an argument. The function has been overloaded to allow for dynamic use. Parameters may be modified by utilizing the `updateKernelArgument()` or `removeKernelArgument()`. There may be only one kernel argument per argument index. That means that only one argument may be supplied with argument index, and the argument index is a unique specifier for an `OpenCL_Argument`. The library will throw an error to the user if they attempt to assign an argument to an argument index that is already in use.

4. After the Kernel file has been specified and all arguments are declared, OpenCL needs to run the text file through a compiler and create a program to run on the OpenCL device. Additionally, it needs to create buffers for writing information to and from the OpenCL device. Once the kernel is set and all kernel arguments have been specified, call StreamOCL's `initialize()` function. This function will parse the program and provide any debug information about the source file so that you can correct any mistakes in it. It will additionally create buffers for reading and writing to the OpenCL Device.

5. Before running the OpenCL program, the data buffers must be written to the OpenCL device. StreamOCL provides a single function for writing all data to the OpenCL device. This can be done by utilizing the 'writeResults()` function.

6. Once the device is prepared to start running, start OpenCL computation by calling StreamOCL's `start()` function. This will begin all associated calculation on the OpenCL device.

7. Finally, once the device has completed all of it's calculations, StreamOCL provides a method to read all of the output through the `readResults()` function. This function will enqueue a command to read any buffer specified as OUTPUT or INOUT from the device to the host.

In the future, a small example will be provided in the library to show utilizing StreamOCL as an interface to the OpenCL API.