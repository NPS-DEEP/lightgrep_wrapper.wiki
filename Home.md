Welcome to the lightgrep_wrapper wiki!

The lightgrep wrapper for liblightgrep provides a simpler interface for using lightgrep:
* Sequences of setup steps are hidden.
* Callback table management is hidden.
* Lightgrep interfaces are decoupled and are not exposed.

## Basic Usage
Here is the basic workflow:

* Obtain a singleton `lw_t` lightgrep wrapper instance.
* Add regular expressions to scan for, providing callback functions to process hits.
* Finalize the regular expression engine.
* Obtain a `lw_scanner_t` scanner instance to scan data with.
* Scan data.  During the scan, scan hits will call your callback functions.

For API please see file `src/lightgrep_wrapper.hpp`.  For example usage please see file `test/tests.cpp`.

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