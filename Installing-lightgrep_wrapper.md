Obtain **lightgrep_wrapper** from GitHub:

    git clone https://github.com/NPS-DEEP/lightgrep_wrapper.git

Build:

    ./bootstrap.sh; configure; make; make install

**lightgrep_wrapper** requires **liblightgrep**.  **liblightgrep** requires GCC 4.6+ or Clang 3.1+, Boost headers 1.49+, and ICU 1.48+.  For details on installing liblightgrep please see https://github.com/strozfriedberg/liblightgrep/blob/master/BUILD.md.
