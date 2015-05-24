The package is composed of three separate components:

- libmat is the shared library that instruments the memory allocation.
- matl is a small launcher that helps instrument a program with libmat.
- mat is the analysis tool.

`libmat` and `matl` are written in C and mat is written in Ada which requires
the GNAT Ada compiler.  By default the mat component is not built.

## Building the libmat and matl launcher



If you only need `libmat` and `matl`, configure and build as follows:

```
./configure
```

## Building the MAT analysis tool

The `mat` analysis tool requires an Ada compiler as well as several components.
On Ubuntu, you will need the following components that you may install as follows:

```
sudo apt-get install gnat gprbuild binutils-dev libiberty-dev libreadline6-dev
```

Then, you must configure, build and install with:

```
./configure --enable-mat --enable-ada-util --enable-ada-bfd
make
make install
```


