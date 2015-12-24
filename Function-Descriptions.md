### Function Descriptions

The purpose of this page is to provide information about how to use each of the functions provided within StreamOCL. Please read about [[how to use StreamOCL|How-to-Use-the-Library]] for a more in-depth explanation on function order and use. These functions are listed in suggested usage order.

#### Table of Contents:


##### Querying Functions
- [[queryPlatforms()|Function-Descriptions#queryplatforms]]
- [[queryAllDevices()|Function-Descriptions#queryalldevices]]
- [[queryDevices()|Function-Descriptions#querydevices]]
- [[queryMemoryInfo()|Function-Descriptions#querymemoryinfo]]

##### OpenCL API Interface Functions
- [[setPlatformID()|Function-Descriptions#setplatformid]]
- [[setDeviceID()|Function-Descriptions#setdeviceid]]
- [[setProgram()|Function-Descriptions#setProgram]]

##### Argument Management Functions
- [[setKernelArgument()|Function-Descriptions#setkernelargument]]
- [[updateKernelArgument()|Function-Descriptions#updatekernelargument]]
- [[removeKernelArgument()|Function-Descriptions#removekernelargument]]
- [[getKernelArgument()|Function-Descriptions#getkernelargument]]

##### Kernel Interface Functions
- [[initialize()|Function-Descriptions#initialize]]
- [[writeBuffers()|Function-Descriptions#writebuffers]]
- [[start()|Function-Descriptions#start]]
- [[readResults()|Function-Descriptions#readresults]]

##### Unavailable Functions
- [[initializeBuffers()|Function-Descriptions#initializebuffers]]

---

#### queryPlatforms()

**Definition**

```C
void OpenCL_Data::queryPlatforms();
```

**Description**

This function queries and displays information about all available OpenCL platforms on the computer.

**Parameters**

This function does not return information and does not accept any information.

_[[top|Function-Definitions]]_

---

#### queryAllDevices()

**Definition**

```C
void OpenCL_Data::queryAllDevices();
```

**Description**

This function queries and displays information about all available OpenCL devices on the computer regardless of OpenCL platform.

**Parameters**

This function does not return information and does not accept any information.

_[[top|Function-Definitions]]_

---

#### queryDevices()

**Definition**

```C
void OpenCL_Data::queryDevices();
```

**Description**

This function queries and displays information about all available OpenCL devices on the specified platform. This function will not work without first calling `setPlatformID()`.

**Parameters**

This function does not return information and does not accept any information.

_[[top|Function-Definitions]]_

---

#### queryMemoryInfo()

**Definition**

```C
void OpenCL_Data::queryMemoryInfo();
```

**Description**

This function queries and displays information about the memory information of the specified device ID. This function will only work after a device is selected by using `setDeviceID()`.

**Parameters**

This function does not return information and does not accept any information.

_[[top|Function-Definitions]]_

---

#### setPlatformID()

**Definition**

```C
void OpenCL_Data::setPlatformID(int index);
```

**Description**

This function will set the internal platform ID of the object to the specified index within the available platforms. To choose the index, first display all available platforms using the `queryPlatforms()` function and utilize the index provided above the description of the platform.

**Parameters**

- _index_: This parameter specifies the index of the platform to use that is provided by the `queryPlatforms()` function.

_[[top|Function-Definitions]]_

---

#### setDeviceID()

**Definition**

```C
void OpenCL_Data::setDeviceID(int index);
```

**Description**

This function sets the internal device ID of the OpenCL device. The index should be chosen from the indices provided by the `queryDevices()` function with the platform specified. `setPlatformID()` must be called before this function can be successful.

**Parameters**

- _index_: The index specifies which ID OpenCL should use. Get the index from the `queryDevices()` function after the `setDeviceID()` function has been called.

_[[top|Function-Definitions]]_

---

#### setProgram()

**Definition**

```C
void OpenCL_Data::setProgram(string kernelFileName, string functionName);
```

**Description**

This function establishes the program and compiles it utilizing OpenCL's compiler. If a compilation fails, this function will print out compilation debug information.

**Parameters**

- _kernelFileName_: This parameter should be a string of the filename to use for parsing. This file should contain the source code to be executed on the device.
- _functionName_: This parameter specifies the name of the kernel function that represents the main entry point for OpenCL functionality. This is the function that will execute on an OpenCL device.

_[[top|Function-Definitions]]_

---

#### setKernelArgument()

**Definition**

```C
void OpenCL_Data::setKernelArgument(int argIndex, void *argument, size_t argumentSize, OpenCL_IO io, OpenCL_MemType memType);
void OpenCL_Data::setKernelArgument(OpenCL_Argument arg);
```

**Description**

This function sets a kernel argument for an OpenCL device's function. This function is overloaded to allow the user to specify arguments in whichever manner they please.

**Parameters**

- _argIndex_: This parameter specifies the argument index within the openCL source file. The first argument of the function is defined as index 0, and increments by 1 for each additional argument.
- _argument_: This is a pointer to the data that should be supplied as the argument
- _argumentSize_: This parameter represents the size of the data pointed to by _argument_ and is a count of bytes.
- _io_: This specifies the IO status of the argument - it can be either INPUT, OUTPUT, or an INOUT.
- _memType_: This specifies the memory type of the argument - it can be GLOBAL, LOCAL, or PRIVATE.
_Alternative_:
- _arg_: This function can be supplied a fully filled out [[OpenCL_Argument parameter|Struct-Definitions#opencl_argument]]. Please read more about the structure to know which parameters to fill out.

_[[top|Function-Definitions]]_

---

#### updateKernelArgument()

**Definition**

```C
void OpenCL_Data::updateKernelArgument(int argIndex, void *argument, size_t argumentSize, OpenCL_IO io, OpenCL_MemType memType);
void OpenCL_Data::updateKernelArgument(OpenCL_Argument arg);	
```

**Description**

This function will update a kernel argument with the specified information. Kernel arguments are unique through their argumentIndex - the argumentIndex cannot be modified. Please remove the argument and re-add it to update the argumentIndex. The function has been overloaded to allow developers to update arguments with ease.

**Parameters**

- _argIndex_: This parameter specifies the argument index within the openCL source file. The first argument of the function is defined as index 0, and increments by 1 for each additional argument.
- _argument_: This is a pointer to the data that should be supplied as the argument
- _argumentSize_: This parameter represents the size of the data pointed to by _argument_ and is a count of bytes.
- _io_: This specifies the IO status of the argument - it can be either INPUT, OUTPUT, or an INOUT.
- _memType_: This specifies the memory type of the argument - it can be GLOBAL, LOCAL, or PRIVATE.
_Alternative_:
- _arg_: This function can be supplied a fully filled out [[OpenCL_Argument parameter|Struct-Definitions#opencl_argument]]. Please read more about the structure to know which parameters to fill out.

_[[top|Function-Definitions]]_

---



#### removeKernelArgument()

**Definition**

```C
void OpenCL_Data::removeKernelArgument(int argIndex);	
```

**Description**

This function will remove a kernel argument from the OpenCL_Data object. The argument removed is specified by the argIndex parameter.

**Parameters**

- _argIndex_: This parameter specifies the argument index within the openCL source file. The first argument of the function is defined as index 0, and increments by 1 for each additional argument.

_[[top|Function-Definitions]]_

---



#### getKernelArgument()

**Definition**

```C
OpenCL_Argument OpenCL_Data::getKernelArgument(int argIndex);	
```

**Description**

This function will provide the argument of a specified argIndex in the form of an [[OpenCL_Argument|Struct-Definitions]] structure.

**Parameters**

- _argIndex_: This parameter specifies the argument index within the openCL source file. The first argument of the function is defined as index 0, and increments by 1 for each additional argument.

**Return**

This function returns an [[OpenCL_Argument|Struct-Definitions]] structure with a copy of the information of the argIndex argument data.

_[[top|Function-Definitions]]_

---


#### initialize()

**Definition**

```C
void OpenCL_Data::initialize();	
```

**Description**

This function initializes an openCL device so that it can be used for calculations. All arguments must be specified before calling this function, as it will establish all of the buffers for the arguments. 

**Parameters**

This function does not accept any input and will provide debug information in terms of visual feedback.

_[[top|Function-Definitions]]_

---

#### writeBuffers()

**Definition**

```C
void OpenCL_Data::writeBuffers();	
```

**Description**

This function will copy all of the data pointed to by the arguments into the OpenCL buffers. Information may be freely modified before this function is called. This writes data to the OpenCL device.

**Parameters**

This function does not accept any input and will provide debug information in terms of visual feedback.

_[[top|Function-Definitions]]_

---

#### start()

**Definition**

```C
void OpenCL_Data::start(int globalWorkSize, int localWorkSize);	
```

**Description**

This function will begin execution of the kernel file on the OpenCL device. To read more about how the input parameters affect execution, please read about how the [[OpenCL runtime|OpenCL-Description]] works.

**Parameters**

- _globalWorkSize_: This parameter specifies the total number of jobs that are to be completed on the OpenCL device.
- _localWorkSize_: This parameter specifies the number of jobs that will be completed by each individual compute unit.

_[[top|Function-Definitions]]_

---

#### readResults()

**Definition**

```C
void OpenCL_Data::readResults();	
```

**Description**

This function reads all of the INOUT and OUTPUT parameters from the OpenCL device back to the host processor.

**Parameters**

This function does not accept any input and will provide debug information in terms of visual feedback.

_[[top|Function-Definitions]]_

---

#### initializeBuffers()

**Definition**

```C
void OpenCL_Data::initializeBuffers();	
```

**Description**

This function initializes all buffers for each argument. This function should not be called by the user, and is called by the `initialize()` function.

**Parameters**

This function does not accept any input and will provide debug information in terms of visual feedback.

_[[top|Function-Definitions]]_

---