Prodigal consists of a single C executable which contains everything you need.  Prodigal runs from the command-line (i.e. terminal window in Linux or MacOSX, or at the DOS command line in Windows).  Binaries are provided with each release; however, you can also install the program other ways as described below.

* [Installing on Mac OS X](#installing-on-mac-os-x)
* [Installing on Generic Unix](#installing-on-generic-unix)
* [Installing on Windows](#installing-on-windows)

### Installing on Mac OS X

You can install on Mac OS X using [homebrew](http://brew.sh) or follow the instructions for the [Generic Unix](#installing-on-generic-unix) installation.  To use the generic instructions, you will need to have [XCode](https://developer.apple.com/xcode/) installed, which provides access to **gcc** and **make**.

To install using homebrew, first install homebrew.  If already installed, make sure you have the latest version.

```bash
$ brew update
```

Then install the prodigal formula.

```bash
$ brew install prodigal
```

### Installing on Generic Unix

By "Generic Unix", we mean any system with **gcc**, **make**, and **install**.  This includes MacOSX (BSD) and all flavors of Linux.

After you have uncompressed the source code, **cd** into the directory and do:

```bash
$ make install 
```

This will install the *prodigal* binary in */usr/local/bin*.  If you wish to put it somewhere else, you can override the **INSTALLDIR** variable in the makefile.

```bash
$ make install INSTALLDIR=/where/i/want/prodigal/
```

Alternatively, you can just do:

```bash
$ make
```

to compile the executable in the current directory and then move it wherever you like.

### Installing on Windows

The Windows binary should be the easiest option (available with each release).

If you do need to compile on Windows, though, you should use either [Cygwin](https://www.cygwin.com/) or [MinGW](http://www.mingw.org/).  Once you have a terminal window with the basic commands like **make**, **install**, and **gcc**, follow the directions for [Installing on Generic Unix](#installing-on-generic-unix).