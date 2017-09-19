**lightgrep_wrapper** requires liblightgrep which requires a newer GCC and also BOOST and ICU.

# Build a newer compiler

Ref. https://gcc.gnu.org/install/index.html.

Note: liblightgrep recommends GCC 4.6+, but code uses set::emplace which requires 4.8.0+ so use GCC 4.9.4.

Also note: 4.9.4 does not yet support constructor that calls another constructor, so change liblightgrep code in thread.h:28 and 30 to not do this.

* Get GCC:

      wget http://www.netgull.com/gcc/releases/gcc-4.9.4/gcc-4.9.4.tar.bz2
      tar jxf gcc-4.9.4.tar.bz2
      cd gcc-4.9.4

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

# install autoconf
liblightgrep command `autoreconf -fi` requires autoconf 2.64+.  Also, the beginning of configure.ac needs hacked to accept the unused default version of autoconf:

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
    // Hack line 3 of configure.ac to accept 2.63 instead of 2.64.
    ~/work/autotools/bin/autoreconf -fi     // still use the newly generated 2.64
    // Also change thread.h:38 and 40 to not call constructor from constructor.

    export PKG_CONFIG_PATH=/home/bdallen/work/local/lib/pkgconfig

    ../configure CC=/home/bdallen/work/local/bin/gcc CXX=/home/bdallen/work/local/bin/c++ LDFLAGS=-L/home/bdallen/work/local/lib --prefix=/home/bdallen/work/local

# Install lightgrep_wrapper

    git clone https://github.com/NPS-DEEP/lightgrep_wrapper.git
    ./bootstrap.sh
    mkdir build
    cd build
    ../configure --prefix=/home/bdallen/work/local
    make
    make install

**lightgrep_wrapper** is now installed.

# Install be_scan
To install be_scan, which uses lightgrep_wrapper, on CentOS 6.8:

    git clone https://github.com/NPS-DEEP/be_scan.git
    cd be_scan
    ./bootstrap.sh
    mkdir build; cd build
    ../configure --prefix=/home/bdallen/work/local
    make
    make install  // before make check for python tests
    export LD_LIBRARY_PATH=/home/bdallen/work/local/lib64   // so libbe_scan.so can find GCC's libstdc++.so.6
    make check