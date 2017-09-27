Welcome to the lightgrep_wrapper wiki!

The **lightgrep_wrapper** library wraps **liblightgrep** to provide a simple regular expression scanner interface:

* Sequences of setup steps are hidden.
* Callback table management is hidden.
* Internal lightgrep interfaces are decoupled and are not exposed.

For more information on liblightgrep:

* Repository: https://github.com/strozfriedberg/liblightgrep
* Lightgrep Cheat Sheet: http://strozfriedberg.github.io/liblightgrep/resources/LightgrepSyntaxCheatSheet.pdf
* Lightgrep syntax and other info: http://strozfriedberg.github.io/liblightgrep

## Basic Usage
Here is the basic **lightgrep_wrapper** workflow:

1) Obtain a `lw_scanner_program_t` scanner program instance, add regular expressions and callback functions to it, and finalize it.
1) Obtain a `lw_scanner_t` scanner instance and use it to scan buffers of data.
1) During the scan, scan hits will call your respective callback functions.  Write these functions to consume your scan hits.

## Additional Resources

* The **lightgrep_wrapper** API is described in [[Using the lightgrep_wrapper API]].
* The **C++** header file is here: [src/lightgrep_wrapper.hpp](https://github.com/NPS-DEEP/lightgrep_wrapper/blob/master/src/lightgrep_wrapper.hpp).
* For example usage please see test file [test/tests.cpp](https://github.com/NPS-DEEP/lightgrep_wrapper/blob/master/test/tests.cpp).
* Also, please refer to the *be_scan* tool, here: [[https://github.com/NPS-DEEP/be_scan]] for a reference implementation of **lightgrep_wrapper**.  The *be_scan* tool implements some of the scanners in [bulk_extractor](https://github.com/simsong/bulk_extractor).
