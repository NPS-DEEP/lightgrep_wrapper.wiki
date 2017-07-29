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

      mkdir build; cd build
      ../configure --disable-flexscanners --enable-lightgrep --prefix=/home/bdallen/work/local CPPFLAGS=-I$HOME/work/local/include LDFLAGS=-L$HOME/work/local/lib