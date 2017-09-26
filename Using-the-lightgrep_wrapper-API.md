The *lightgrep_wrapper* library provides simple interfaces to the *liblightgrep* scan tool available at [[https://github.com/jonstewart/liblightgrep]].  The C++ header file is available at [src/lightgrep_wrapper.hpp](https://github.com/NPS-DEEP/lightgrep_wrapper/blob/master/src/lightgrep_wrapper.hpp).  Example usage is available in [tests.cpp](https://github.com/NPS-DEEP/lightgrep_wrapper/blob/master/test/tests.cpp).

Here is the basic *lightgrep_wrapper* usage workflow:

1) Create a lightgrep_wrapper scanner program using `lw_scanner_program_t` and configure it with regular expressions and callback functions.
1) Create scanner instances of `lw_scanner_t` and scan data streams for matches.  On matches, your callback function will be called.  Within your callback function, you may use the `read_buffer` helper function to read actual match data and use your `user_data` to help consume your matches.

# Working with the Callback Function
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
* After `finalize_program`: Create `scanner_t` objects that use the scanner program.  Calls to `add_regex` will fail.

Here are the `lw_scanner_program_t` interfaces:

* `lw_scanner_program = lw_scanner_program_t()`

  Obtain a fresh unconfigured scanner program.

* `status = lw_scanner_program.add_regex(regex, character_encoding, is_case_insensitive, is_fixed_string, callback_function`

  Add a regular expression to the program.  Parameters are:

  * `regex` The regular expression, see http://strozfriedberg.github.io/liblightgrep for syntax.
  * `character_encoding` The character encoding to target the scan for, for example `UTF-8` or `UTF-16LE`.
  * `is_case_insensitive` True to match upper and lower case, false to match exact case.
  * `is_fixed_string` False=grep, true=fixed-string.  Use false.
  * `callback_function` The callback function to call for patterns that match this regular expression.

* `lw_scanner_program.finalize_program(is_determinized)`

  Finalize the scanner program.  Once finalized, you can create scanners using `lw_scanner_t` and you can no longer use `lw_scanner_program.add_regex`.  Parameters are:

  * `is_determinized` False=NFA, true=DFA(pseudo).  Use false.  See [liblightgrep]( https://github.com/LightboxTech/liblightgrep).

## The Scanner
Use lightgrep wrapper scanner `lw_scanner_t` to perform scans on buffers of data.  Interfaces:

* `lw_scanner = lw_scanner_t(lw_scanner_program, *user_data)`

  Create a lightweight scanner object to use for scanning.  Parameters:

  * `lw_scanner_program` A constant reference to the scanner program.
  * `*user_data` Your user data containing the context you will need for your callback function to consume your scan hits.

* `is_valid = lw_scanner.program_is_finalized`

  If false, the scanner program has not been initialized and the scanner will fail.  You may check this to see if the scanner initialized correctly.

* `lw_scanner.scan(stream_offset, buffer, size)`

  Scan the `size` bytes of `buffer`.  Use `stream_offset` as the offset to the start of the buffer so that scan hits can know the hit offset with respect to the beginning of the stream rather than with respect to the beginning of the buffer.  Call `scan` repeatedly to scan a stream of buffers.  Hits near the end of a given scanned buffer may not be reported but if the match may extend into the next buffer.  This is good because it ensures the full match can be captured.  These uncompleted matches are captured in the next buffer or are captured during a finalize operation.

* `lw_scanner.scan_finalize()`

  Finalize the scan, capturing any uncompleted matches.

* `lw_scanner.scan_fence_finalize(stream_offset, buffer, size)

  Scan the `size` bytes of `buffer`, using `stream_offset` as the offset to the start of the buffer.  Capture uncompleted hits that start before `buffer` and may extend into the buffer.  Do not capture hits that start in `buffer`; they are past the fence.

* `byte_string = read_buffer(buffer_offset, previous_buffer, previous_buffer_size, buffer, buffer_size, offset, length, padding)`

  This convenience function reads a byte string given a buffer offset, two buffers that may contain the bytes to read, the offset into the buffers, the length to read, and padding bytes:

  * `buffer_offset


As a convenience, a read_buffer function is provided to assist callback functions in obtaining match data given the match offset and match size:

    /**
     * This convenience function provides a read service for reading
     * match data in a streaming context.  You provide the buffer
     * and the previous buffer to read from, the offset to the buffer,
     * the offset and length of where to read, and any requested
     * additional padding to read.  The returned data may be smaller
     * than requested if the span requested is outside the bounds of
     * the two buffers you provide.
     *
     * Two buffers are provided to support stream scanning, where scans
     * started in one buffer may not be identified until scanning
     * in the next buffer.  It is your responsibility to provide a large
     * enough previous buffer in order to read all requested bytes.
     *
     * Parameters:
     *   buffer_offset - The offset to your buffer.
     *   previous_buffer - The buffer adjacent but before your buffer.
     *   previous_buffer_size - The size, in bytes, of your previous buffer.
     *   buffer - The buffer that backs your data being scanned.
     *   buffer_size - The size, in bytes, of your buffer.
     *   offset - The offset to the data to read.
     *   length - The length, in bytes, of the data to read.
     *   padding - Padding, in bytes, before and after the data to read,
     *             or 0 for no padding.
     *
     * Returns:
     *   The data from the buffers, which may be incomplete if the buffers
     *   you provide do not sufficiently back the read you request.
     */
    std::string read_buffer(const size_t buffer_offset,
                            const char* const previous_buffer,
                            const size_t previous_buffer_size,
                            const char* const buffer,
                            const size_t buffer_size,
                            const size_t offset,
                            const size_t length,
                            const size_t padding);

