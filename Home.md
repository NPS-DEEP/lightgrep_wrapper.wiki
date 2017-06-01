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

## Lightgrep Wrapper API
**These notes are old.**

* For API please see file `src/lightgrep_wrapper.hpp`.
* For usage please see file `test/tests.cpp`.

### `regex_settings_t`
Configure your regular expression settings for each regular expression as desired:

* `string encoding` - "UTF-8", "UTF-16LE", maybe more.
* `bool is_case_insensitive` - upper/lower case sensitivity.
* `bool is_fixed_string` - false for grep, true for fixed-string, use grep.

### `lw_t`
`lw_t` is the lightgrep wrapper.  It creates the singleton object that we work with.  Use it to do the following:
* Add regular expression definitions.
* When done adding definitions, finalize them before scanning.
* Once finalized, get a scanner to scan with.  Get a scanner for each CPU, they are threadsafe.

Interfaces:

* `lw_t::get()` - Get the singleton lightgrep wrapper.
* `string add_regex(string regex, regex_settings_t settings, callback_function f)` - Add a regular expression definition.  Returns "" if okay else error message.
* `finalize_regex()` - Finalize the regular expression definitions so they can be used.
* `lw_scanner_t* scanner = new_scanner()` - Get a threadsafe scanner.  Delete it when done to avoid a memory leak.

### `lw_scanner_t`
Once the regular expression definitions and callbacks are set up and finalized and you have obtained a scanner instance from `lw_t` for your thread, you may begin scanning.  Here are the scanner interfaces:

* `scan(char* buffer, size_t size)` - Scan bytes.  Your callback functions will process the scan hits.  Call this repeatedly to scan streams that are larger than your buffer.
* `scan_fence(char* buffer, size_t size)` - Scan bytes but only accept scan hits that started before the fence.  Do not start tracking potential hits after the fence.
* `scan_finalize()` - End scanning, accepting any active hits that are valid.

### The Callback Function
The callback function shall have strong typing based on a typedef.  This type may be a typedef parameter to `lw_t`, TBD.
