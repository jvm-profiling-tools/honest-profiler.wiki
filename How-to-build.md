## Installing Dependencies

For Java dependencies look in the `pom.xml` file, these will be installed
automatically, apart from the protobuf compiler. Native dependencies are:

unittest++ - a unit testing library
boost iostreams - used for portable memory mapped files
protobuf-compiler - the compiler for protobuf messages

To install :

 * On debian/ubuntu:

        sudo apt-get install libunittest++-dev libboost-iostreams-dev protobuf-compiler npm

 * On Arch Linux:

        yaourt -S base-devel unittestpp boost boost-libs protobuf nodejs

 * On Fedora:

        yum install protobuf-compiler boost-devel unittest-cpp-devel npm

## Notes on JDK Version

The profiling agent will happily run under OpenJDK, but in order to use the Javafx UI you
need to use the Oracle JDK.

## Compiling

```
export LC_ALL=C
mvn package
```

If you just want to compile the C++ code then the `Makefile` works independently
of maven. You must have `$JAVA_HOME`  pointing to a JDK install in order to
compile the C++ component because it relies on jvmti.h.

## Installation

After running `mvn package` you will get a zip file called `target/honest-profiler.zip`. You can extract this to a directory and run it from there.

see [How to Run](How to Run) for details on how to use the profiler.