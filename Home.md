Welcome to the lightgrep_wrapper wiki!

## API
### `settings_t`
Configure an expression definition with these settings:

* `encoding` - "UTF-8" or "UTF-16LE", maybe more.
* `bool is_case_insensitive` - upper/lower case sensitivity.
* `bool is_fixed_string` - false for grep, true for fixed-string, use grep.

### `lg_wrap_t`
This is the singleton lightgrep wrapper.  Use it to do the following:
* Add expression definitions.
* When done adding expression definitions, finalize them so scanning can happen.
* When finalized, get a scanner to scan buffers of data with.  Get a scanner for each CPU, they are threadsafe.

Interfaces:

* `lg_wrap_t::get()` - Get the singleton lightgrep wrapper
* `add_exp_def(string regex, settings_t settings, callback_function f)` - Add a regular expression definition.
* `finalize_exp_def()` - Finalize the regular expression definitions so they can be used.
* `lg_wrap_scanner_t* scanner = new_scanner()` - Get a threadsafe scanner.  Delete it when done to avoid memory leak.

### `lg_wrap_scanner_t`
Once the regular expression definitions and callbacks are set up and finalized, obtain a scanner instance for your thread.  Here are its interfaces:

* `

* 
* `lg_wrap_t.get()` Return the wrapper singleton
* `add_expression(string regex,  settings_t settings, callback function)`