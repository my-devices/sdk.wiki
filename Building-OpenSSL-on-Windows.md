In order to build OpenSSL on Windows for WebTunnelAgent using Visual Studio 2015/2017, follow these steps:

# Set Up Prerequisites

Download and install the following software packages:

* [7-Zip](http://www.7-zip.org/) to unpack the OpenSSL source code archive (.tar.gz)
* Perl ([ActiveState](https://www.activestate.com/activeperl/downloads)) in order to build OpenSSL

# Get OpenSSL Sources

* Get the OpenSSL sources from the [OpenSSL Downloads Page](https://www.openssl.org/source/).
* Unpack the source code package (openssl-1.0.2l.tar.gz) using 7-zip. This is a two-step process. First,
  expand the GZip-compressed _.tar.gz_, then unpack the _openssl-1.0.2l.tar_ file, resulting in a directory named
  _openssl-1.0.2l_.

# Build OpenSSL Static Libraries

Launch a _VS2015 x86 Native Tools Command Prompt_ or _VS2017 x86 Native Tools Command Prompt_ and _cd_ into the _openssl-1.0.2l_ directory. Then run the following commands:

## Configure OpenSSL

Configure OpenSSL to be installed into _C:\OpenSSL-Win32_. You can of course also specify a different directory.
 
```
> perl Configure VC-WIN32 no-asm --prefix=C:\OpenSSL-Win32
> ms\do_ms
```

## Build OpenSSL Libraries

This will take a couple of minutes.

```
> nmake -f ms\nt.mak 
```

## Install OpenSSL Libraries

This will install the libraries, executables and header files into the directory specified in the Configure step.

```
> nmake -f ms\nt.mak install
```

Congratulations, you have successfully built OpenSSL.
