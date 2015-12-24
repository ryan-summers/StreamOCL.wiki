### Enumeration Definitions
StreamOCL utilizes two enumerations within it's functionality.
- [[OpenCL_MemType|Enum-Definitions#opencl-memtype]]
- [[OpenCL_IO|Enum-Definitions#opencl-io]]

---

#### OpenCL_MemType

**Definition:** 
```C
typedef enum {
	GLOBAL,
	LOCAL,
	PRIVATE
} OpenCL_MemType;
```

**Description:** The `OpenCL_MemType` enumeration is used to specify whether memory utilizes LOCAL, GLOBAL, or PRIVATE memory space within the OpenCL device. When utilizing local memory space on an OpenCL device, developers MUST provide a global memory space for the information and then copy the global data into a local memory space internally on the OpenCL Device. This constraint is due to OpenCL's specification that all local memory spaces are initialized to 0. This argument should match the argument specified within the kernel source file.

---

#### OpenCL_IO
**Definition:**
```C
typedef enum {
	INPUT,
	OUTPUT,
	INOUT
} OpenCL_IO;
```
**Description:** The `OpenCL_IO` enumeration specifies whether or not an argument is an input or an output. Inputs are only written and not read, while outputs are only read and never written. Parameters specified as INOUT are both written to and read from the OpenCL device.

