### Structure Definitions
StreamOCL utilizes a single structure in its functionality. It is not important to understand this structure to use the library, as it is largely used internally. This structure was provided as a convenience to end users in hopes that some may find it useful.

---

#### OpenCL_Argument
**Definition:**
```C
typedef struct {
	int argumentIndex;
	void *argument;
	size_t argumentSize;
	OpenCL_IO io;
	OpenCL_MemType memType;
	cl_mem buffer;
} OpenCL_Argument;
```
**Description:** This structure defines all the important parameters of an OpenCL kernel argument

**Parameters:**
- _argumentIndex_: This parameter specifies the argument index within the OpenCL kernel file. OpenCL defines the first argument within a kernel file as argument index 0.
- _argument_: This parameter should be a pointer to the memory that makes up the kernel argument
- _argumentSize_: This parameter should specify the size of the memory (in bytes) pointed to by _argument_.
- _io_: This parameter specifies whether the argument is an input, output, or inout. Please see [[OpenCL_IO|Enum-Definitions#opencl_io]].
- _memType_: This parameter specifies what type of memory the argument is within the OpenCL device. Please see [[OpenCL_MemType|Enum-Definitions#opencl_memtype]] for more information.
- _buffer_: This parameter should not be created by the user. This parameter will be created when the `initialize()` function is called.