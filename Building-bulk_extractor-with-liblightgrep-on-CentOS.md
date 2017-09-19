Ref https://github.com/NPS-DEEP/lightgrep_wrapper/wiki/Notes-for-building-on-CentOS-6.8

# Compare against liblightgrep using bulk_extractor

* First Install TRE

      mkdir tre
      cd tre
      wget http://laurikari.net/tre/tre-0.8.0.tar.bz2
      tar jxf tre-0.8.0.tar.bz2
      cd tre-0.8.0
      mkdir build; cd build
      ../configure --prefix=/home/bdallen/work/local
* Configure bulk_extractor

  Ensure that environment variables are set up:

      export BOOST_ROOT=/home/bdallen/work/local_boost
      export LD_LIBRARY_PATH=/home/bdallen/work/local/lib:/home/bdallen/work/local/lib64
      export PKG_CONFIG_PATH=/home/bdallen/work/local/lib/pkgconfig

  Fix `bulk_extractor/configure.ac` to find libraries that lightgrep needs by placing this line before line `if test x"$lightgrep" == x"yes"; then`:

      LIBS="-licuuc -licudata $LIBS"

  Build bulk_extractor with lightgrep instead of flex:

      sh bootstrap.sh
      mkdir build; cd build
      ../configure --prefix=/home/bdallen/work/local  --disable-flexscanners --enable-lightgrep
      make

  At this point, you might run `bulk_extractor` from `build/src/bulk_extractor` rather than installing it with `make install`, for example:

      ~/work/gits/bulk_extractor/build/src/bulk_extractor -o z170731 AE1001-1004.E01_1470083869.raw

