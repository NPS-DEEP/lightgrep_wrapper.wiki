**lightgrep_wrapper** requires liblightgrep which requires a newer GCC and also BOOST and ICU.

# Build a newer compiler, GCC 4.6+
Ref. https://gcc.gnu.org/install/index.html.

* Get GCC:

      wget http://www.netgull.com/gcc/releases/gcc-4.6.4/gcc-4.6.4.tar.gz
      tar -xvzf gcc-4.6.4.tar.gz
      cd gcc-4.6.4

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

# Install ICU

    svn export http://source.icu-project.org/repos/icu/icu/tags/release-49-1-2/
    cd release-49-1-2/source
    ./configure --prefix=/home/bdallen/work/local
    make
    make install

# install autoconf
liblightrep command `autoreconf -fi` requires autoconf 2.64+.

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
    ~/work/autotools/bin/autoreconf -fi

    
