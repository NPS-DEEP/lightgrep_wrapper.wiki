The *lightgrep_wrapper* library provides simple interfaces to the *liblightgrep* scan tool available at [[https://github.com/jonstewart/liblightgrep]].  The C++ header file is available at [src/lightgrep_wrapper.hpp](https://github.com/NPS-DEEP/lightgrep_wrapper/blob/master/src/lightgrep_wrapper.hpp).  Example usage is available in [tests.cpp](https://github.com/NPS-DEEP/lightgrep_wrapper/blob/master/test/tests.cpp).

Here is the basic *lightgrep_wrapper* usage workflow:

1) Create a lightgrep_wrapper scanner program using `lw_scanner_program_t` and configure it with regular expressions and callback functions.
1) Create scanner instances of `lw_scanner_t` and scan data streams for matches.  On matches, your callback function will be called.  Within your callback function, you may use the `read_buffer` helper function to read actual match data and use your `user_data` to help consume your matches.

# Working with Callback Functions
Prepare callback functions to go with your regular expressions.  When a scanner finds a regex match, its associated callback function will be called.  Here is the syntax for callback functions:

    typedef void (*scan_callback_function_t)(const uint64_t start,
                                             const uint64_t size,
                                             void* user_data);

where

* `start` is the offset of the scan hit with respect to the beginning of your scan stream.
* `size` is the size of the scan hit.
* `user_data` is your user data.  You consume the match using information in `user_data`.  In [tests.cpp](https://github.com/NPS-DEEP/lightgrep_wrapper/blob/master/test/tests.cpp), `user_data` contains buffer pointers suitable for printing matches directly.  In *be_scan* at https://github.com/NPS-DEEP/be_scan/blob/master/src/scanner_data.hpp, `user_data` includes a pointer to an Artifacts queue.  The callback function pushes to this Artifacts queue.  The Artifacts queue is consumed when the *be_scan* interface is used to pull from it.

## The Scanner Program
The lightgrep wrapper scanner program `lw_scanner_program_t` contains the regular expressions and the callback functions that `scanner_t` scanners will use.  The scanner program has two states:
* Before `finalize_program`: Call `add_regex` to add regular expressions and callback functions.  You cannot create `scanner_t` objects from scanner programs that have not been finalized.
* After `finalize_program`: Create `scanner_t` objects that use the scanner program.  Calls to `add_regex` will return an error.

Here are the `lw_scanner_program_t` interfaces:

* `lw_scanner_program = lw_scanner_program_t()`

  Obtain a fresh unconfigured scanner program.

* `status = lw_scanner_program.add_regex(regex, character_encoding, is_case_insensitive, is_fixed_string, callback_function`

  Add a regular expression to the program.  Parameters are:

  * `regex` The regular expression, see http://strozfriedberg.github.io/liblightgrep for syntax.
  * `character_encoding` The character encoding to target the scan for, for example `UTF-8` or `UTF-16LE`.
  * `is_case_insensitive` True to match upper and lower case, false to match exact case.
  * `is_fixed_string` False=grep, true=fixed-string.  Use false.
  * `callback_function` Your callback function to call for patterns that match this regular expression.

* `lw_scanner_program.finalize_program(is_determinized)`

  Finalize the scanner program.  Once finalized, you can create scanners using `lw_scanner_t` and you can no longer use `lw_scanner_program.add_regex`.  Parameters are:

  * `is_determinized` False=NFA, true=DFA(pseudo).  Use false.  See [liblightgrep]( https://github.com/LightboxTech/liblightgrep).

## The Scanner
Use lightgrep wrapper scanner `lw_scanner_t` to perform scans on buffers of data.  Interfaces:

* `lw_scanner = lw_scanner_t(lw_scanner_program, *user_data)`

  Create a lightweight scanner object to use for scanning.  Parameters:

  * `lw_scanner_program` A constant reference to the scanner program.
  * `*user_data` A pointer to your user data containing the context you will need for your callback function to consume your scan hits.

* `is_valid = lw_scanner.program_is_finalized`

  Use this to make sure your scanner program was finalized.  If the scanner program has not been finalized then the scanner will fail.  You may check this to see if the scanner initialized correctly.

* `lw_scanner.scan(stream_offset, buffer, size)`

  Scan the `size` bytes of `buffer`.  Use `stream_offset` as the offset to the start of the buffer so that scan hits can know the hit offset with respect to the beginning of the stream.  Call `scan` repeatedly to scan a stream of buffers.  Hits near the end of a given scanned buffer may not be reported because the match may extend into the next buffer.  This is good because it ensures the full match can be captured.  These uncompleted matches are captured while scanning the next buffer or are captured during a finalize operation.

* `lw_scanner.scan_finalize()`

  Finalize the scan, capturing any uncompleted matches.

* `lw_scanner.scan_fence_finalize(stream_offset, buffer, size)`

  Scan the `size` bytes of `buffer`, using `stream_offset` as the offset to the start of the buffer.  Captures uncompleted hits that start before `buffer` and may extend into the buffer.  Does not capture hits that start in `buffer`; they are after the fence.

* `byte_string = read_buffer(buffer_offset, previous_buffer, previous_buffer_size, buffer, buffer_size, offset, length, padding)`

  This convenience function reads a string of bytes given a buffer offset, two buffers that should enclose the bytes to read, the offset into the buffers to begin the read, the length to read, and padding bytes to read:

  * `buffer_offset` The stream offset to `buffer`.
  * `previous_buffer` The buffer before but adjacent to `buffer`
  * `previous_buffer_size` The size of `previous_buffer`.
  * `buffer` The buffer that `buffer_offset` points to the beginning of.
  * `buffer_size` The size of `buffer`.
  * `offset` The stream offset to the data to read.  Unless constrained by the beginning or end of your stream, the two buffers should fully contain the byte string to read.
  * `length` The number of bytes to read.
  * `padding` The number of padding bytes to read before `offset` and after `offset+length` or `0` for none.  Padding allows context bytes around the match being read.
