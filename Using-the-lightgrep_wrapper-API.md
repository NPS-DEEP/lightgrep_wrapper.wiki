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
Use a scanner program object to build a scanner program.  Here is the constructor:

    /**
     * Begin a scanner program instance.
     */
    lw_scanner_program_t();

  Call add_regex to add regular expressions to scan for:

    /**
     * Add a regular expression to scan for.
     *
     * Parameters:
     *   regex - The regular expression text.
     *   character_encoding - Encoding, for example UTF-8, UTF-16LE.
     *   is_case_insensitive - Select upper/lower case insensitivity.
     *   is_fixed_string - false=grep, true=fixed-string.  Use false.
     *   callback_function - The function to call to service hits associated
     *                       with this regular expression.
     *
     * Returns:
     *   "" if accepted else error text on failure.
     */
    std::string add_regex(const std::string& regex,
                          const std::string& character_encoding,
                          const bool is_case_insensitive,
                          const bool is_fixed_string,
                          scan_callback_function_t f);

Once done adding regular expressions, call finalize_program:

    /**
     * Finalize the regular expression scanner program used for scanning.
     * Once finalized, the program becomes valid, cannot be changed, and
     * may be provided to scanners,
     *
     * Parameters:
     *   is_determinized - false=NFA, true=DFA(pseudo).  Use false.  See
     *                     liblightgrep.
     */
    void finalize_program(bool is_determinized);

Once finalized, you can create scanners and you can no longer add more regular expressions.

## Scanners
Create a scanner object, providing a constant reference to the scanner program and a pointer to your user data:

    /**
     * Instantiate a scanner instance that you can use for scanning.
     * Fails with assert if scanner_program has not been finalized.
     *
     * Parameters:
     *   scanner_program - The scanner prrogram containing the regex program
     *           and the function callbacks that the scanner will use.
     *   user_data - The user data that this scanner will use.  Use it to
     *           save information about matches.
     */
    lw_scanner_t(const lw_scanner_program_t& scanner_program,
                 void* user_data);

If the scanner program has not been initialized the scanner will fail.  You may check `program_is_finalized` to see if the scanner initialized correctly:

    /**
     * True when the scanner program has been finalized.  The scanner will
     * fail if the scanner program has not been finalized.
     */
    const bool program_is_finalized;

You may scan multiple buffers as a data stream.  When done scanning, wrap up any open matches using scan_finalize or scan_fence_finalize.  Here are these interfaces:

    /**
     * Scan bytes of data from a buffer.  Call repeatedly, as needed,
     * to scan a data stream that is larger than your buffer.
     *
     * Parameters:
     *   stream_offset - The offset into the stream to the start of the buffer.
     *   buffer - The buffer to scan.
     *   size - The size, in bytes, of the buffer to scan.
     *
     * Returns:
     *   Nothing, but the associated callback function is called for each
     *   match.
     */
    void scan(uint64_t stream_offset, const char* const buffer, size_t size);

    /**
     * End scanning, accepting any active hits that are valid.
     *
     * Parameters:
     *   buffer - The buffer to scan.
     *   size - The size, in bytes, of the buffer to scan.
     *
     * Returns:
     *   Nothing, but the associated callback function is called for each
     *   active match that is valid.  This can happen when a match being
     *   tracked could have been longer if there were more data.
     */
    void scan_finalize();

    /**
     * Scan into more bytes of data in order to find matches that started
     * before the fence but span across it, then end scanning, accepting
     * any hits that are valid.
     *
     * Parameters:
     *   stream_offset - The offset into the stream to the start of the buffer.
     *   buffer - The buffer to scan.
     *   size - The size, in bytes, of the buffer to scan.
     *
     * Returns:
     *   Nothing, but the associated callback function is called for each
     *   match that started before the fence.
     */
    void scan_fence_finalize(uint64_t stream_offset,
                             const char* const buffer, size_t size);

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

