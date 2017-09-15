Welcome to the lightgrep_wrapper wiki!

The lightgrep wrapper for liblightgrep provides a simpler interface for using lightgrep:
* Sequences of setup steps are hidden.
* Callback table management is hidden.
* Lightgrep interfaces are decoupled and are not exposed.

## Basic Usage
Here is the basic workflow:

1) Obtain a `lw_scanner_program_t` scanner program instance and configure it:
    1) Add regular expressions and callback functions.
    1) Finalize the program.
1) Obtain a `lw_scanner_t` scanner instance.
1) Scan buffers of data.  During the scan, scan hits will call your respective callback functions.  Write these functions to consume your scan hits.

For more information on the API, please see the [[lightgrep_wrapper library]].  For **C++** usage, please see header file `src/lightgrep_wrapper.hpp`.  For example usage please see the test file `test/tests.cpp`.

# Requirements

* **lightgrep_wrapper** requires liblightgrep.
* **liblightgrep** requires:

  * GCC 4.6+ or Clang 3.1+
  * Boost headers 1.49+
  * ICU 1.48+

# Download
Obtain from GitHub:

    git clone https://github.com/NPS-DEEP/lightgrep_wrapper.git
Build:

    configure; make; make install