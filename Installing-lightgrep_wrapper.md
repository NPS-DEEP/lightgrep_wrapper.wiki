Obtain **lightgrep_wrapper** from GitHub:

    git clone https://github.com/NPS-DEEP/lightgrep_wrapper.git

Build:

    ./bootstrap.sh; configure; make; make install

Requirements:

* **lightgrep_wrapper** requires **liblightgrep**.
* **liblightgrep** requires:

  * GCC 4.6+ or Clang 3.1+
  * Boost headers 1.49+
  * ICU 1.48+
