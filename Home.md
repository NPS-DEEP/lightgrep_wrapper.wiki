Welcome to the lightgrep_wrapper wiki!

The **lightgrep_wrapper** library wraps **liblightgrep** to provide a simple regular expression scanner interface:

* Sequences of setup steps are hidden.
* Callback table management is hidden.
* Internal lightgrep interfaces are decoupled and are not exposed.

For more information on liblightgrep:

* Repository: https://github.com/LightboxTech/liblightgrep
* Lightgrep Cheat Sheet: http://strozfriedberg.github.io/liblightgrep/resources/LightgrepSyntaxCheatSheet.pdf
* Lightgrep syntax and other info: http://strozfriedberg.github.io/liblightgrep

## Basic Usage
Here is the basic **lightgrep_wrapper** workflow:

1) Obtain a `lw_scanner_program_t` scanner program instance and configure it:
    1) Add regular expressions and callback functions.
    1) Finalize the program.
1) Obtain a `lw_scanner_t` scanner instance.
1) Scan buffers of data.  During the scan, scan hits will call your respective callback functions.  Write these functions to consume your scan hits.

## Additional Resources

* The **lightgrep_wrapper** API is described here: [[lightgrep_wrapper API]].
* The **C++** header file is here: `src/lightgrep_wrapper.hpp`.
* For example usage please see the test file `test/tests.cpp`.
* Also, please refer to the *be_scan* tool, here: [[https://github.com/NPS-DEEP/be_scan]] for a reference implementation of **lightgrep_wrapper**.  The *be_scan* tool implements some of the scanners in *bulk_extractor*.  *bulk_extractor* is available here: https://github.com/simsong/bulk_extractor.

# Requirements

* **lightgrep_wrapper** requires **liblightgrep**.
* **liblightgrep** requires:

  * GCC 4.6+ or Clang 3.1+
  * Boost headers 1.49+
  * ICU 1.48+

# Download
Obtain **lightgrep_wrapper** from GitHub:

    git clone https://github.com/NPS-DEEP/lightgrep_wrapper.git
Build:

    ./bootstrap.sh; configure; make; make install