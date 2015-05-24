The package is composed of three separate components:

- libmat is the shared library that instruments the memory allocation.
- matl is a small launcher that helps instrument a program with libmat.
- mat is the analysis tool.

libmat and matl are written in C and mat is written in Ada which requires
the GNAT Ada compiler.  By default the mat component is not built.
If you only need libmat and matl, configure and build as follows:

```
./configure
```

