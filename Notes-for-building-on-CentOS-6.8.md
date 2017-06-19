The CentOS 6.8 compiler is too old.  Build a newer compiler, ref. https://gcc.gnu.org/install/index.html.

Compiler:

    wget http://www.netgull.com/gcc/releases/gcc-4.6.4/gcc-4.6.4.tar.gz
    tar -xvzf gcc-4.6.4.tar.gz
    cd gcc-4.6.4
    ../configure --prefix=/home/bdallen/work/local

But need GMP:

    wget https://ftp.gnu.org/gnu/gmp/gmp-6.1.2.tar.bz2
    tar jxf gmp-6.1.2.tar.bz2
    cd gmp-6.1.2
    ./configure --prefix=/home/bdallen/work/local
    make
    make install
    make check // recommended

Need MPFR:

    wget http://www.mpfr.org/mpfr-current/mpfr-3.1.5.tar.bz2
    tar jxf mpfr-3.1.5.tar.bz2
    cd mpfr-3.1.5
    ./configure --prefix=/home/bdallen/work/local --with-gmp=/home/bdallen/work/local
    make
    make install
    make check

Need MPC:

    wget ftp://ftp.gnu.org/gnu/mpc/mpc-1.0.3.tar.gz
    tar -xvzf mpc-1.0.3.tar.gz
    cd mpc-1.0.3
    ./configure --prefix=/home/bdallen/work/local --with-gmp=/home/bdallen/work/local --with-mpfr=/home/bdallen/work/local
    make
    make install
    make check

Compiler:

    ../configure --prefix=/home/bdallen/work/local --with-gmp=/home/bdallen/work/local --with-mpfr=/home/bdallen/work/local --with-mpc=/home/bdallen/work/local

No, try this instead:  From https://gcc.gnu.org/wiki/FAQ#configure

    ./contrib/download_prerequisites
    mkdir gcc_build
    cd gcc_build
    ../configure --prefix=/home/bdallen/work/local

No, disable 32-bit configuration:

    ../configure --prefix=/home/bdallen/work/local --disable-multilib
    

