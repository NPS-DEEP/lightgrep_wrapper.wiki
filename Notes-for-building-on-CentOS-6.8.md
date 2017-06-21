**lightgrep_wrapper** requires liblightgrep which requires a newer GCC and also BOOST and ICU.

# Build a newer compiler, GCC 4.6+
Ref. https://gcc.gnu.org/install/index.html.

* Get GCC:

      wget http://www.netgull.com/gcc/releases/gcc-4.6.4/gcc-4.6.4.tar.gz
      tar -xvzf gcc-4.6.4.tar.gz
      cd gcc-4.6.4

  Looks like 4.6.4 is too old, can't parse thread.h:28: constructor that calls another constructor.  Use 4.7.4:

      wget http://www.netgull.com/gcc/releases/gcc-4.7.4/gcc-4.7.4.tar.bz2
      tar jxf gcc-4.7.4.tar.bz2
      cd gcc-4.7.4

* Get requisite packages, ref. https://gcc.gnu.org/wiki/FAQ#configure:

      ./contrib/download_prerequisites

* Make build directory, build with 32-bit configuration disabled:

      mkdir gcc_build
      cd gcc_build
      ../configure --prefix=/home/bdallen/work/local --disable-multilib
      make
      make install

# Install Boost 1.4.9+

* Get Boost

      wget https://sourceforge.net/projects/boost/files/boost/1.49.0/boost_1_49_0.tar.bz2
      tar jxf boost_1_49_0.tar.bz2
      ./bootstrap.sh --prefix=/home/work/local_boost
      ./b2
      ./b2 install
      export BOOST_ROOT=/home/bdallen/work/local_boost
      export LD_LIBRARY_PATH=/home/bdallen/work/local_boost/lib    // for liblightgrep's configure.ac


# Install ICU

    svn export http://source.icu-project.org/repos/icu/icu/tags/release-49-1-2/
    cd release-49-1-2/source
    ./configure --prefix=/home/bdallen/work/local
    make
    make install

# install autoconf
liblightrep command `autoreconf -fi` requires autoconf 2.64+.  Also, the beginning of configure.ac needs hacked to accept the unused default version of autoconf:

    mkdir autotools; cd autotools
    wget ftp://ftp.gnu.org/pub/gnu/autoconf/autoconf-2.64.tar.gz
    tar -xvzf autoconf-2.64.tar.gz
    cd autoconf-2.64
    mkdir ~/work/autotools
    ./configure --prefix=/home/bdallen/work/autotools
    make
    make install

# Install liblightgrep
Ref. https://github.com/strozfriedberg/liblightgrep/blob/master/BUILD.md

    git clone --recursive git://github.com/LightboxTech/liblightgrep.git
    cd liblightgrep
    // hack line 3 of configure.ac to accept 2.63 instead of 2.64.
    ~/work/autotools/bin/autoreconf -fi     // still use the newly generated 2.64

    export PKG_CONFIG_PATH=/home/bdallen/work/local/lib/pkgconfig

    ../configure CC=/home/bdallen/work/local/bin/gcc CXX=/home/bdallen/work/local/bin/c++ LDFLAGS=-L/home/bdallen/work/local/lib --prefix=/home/bdallen/work/local
    
