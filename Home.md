# Memory Analysis Tool

# Memory Profiling
To profile the program memory, there are two environment variables that must be configured.
The first one **LD_PRELOAD** is used by the dynamic linker to load the libgpmat.so shared library.

> export LD_PRELOAD=/lib/libgpmat.so

The second environment variable to setup is **MAT_SERVER** which is used by the libgmpat.so shared
library to either write the memory profiling events to a file or send them to the matp server.

> export MAT_SERVER=file://prog-name
