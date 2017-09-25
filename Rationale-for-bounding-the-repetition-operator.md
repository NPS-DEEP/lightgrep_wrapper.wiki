This page illustrates how that the regex pattern you use impacts scan speed.  Conclusion: Do not use the unbounded `S*` repetition operator.  Instead, use the bounded `S{n,m}` operator.

The following measurements are taken on specific 64K byte patterns using the bulk_extractor lightgrep email regex.

* UTF-16LE represents lightgrep UTF16 mode.
* U_EMAIL represents a UTF8 encoding of a UTF16 pattern using `\0` characters.
* `+` means 1 or more of a pattern for unlimited match length
* `{1,64}` means 1 to 63, `1,256` means 1 to 255 of a pattern for limited match length.

## UTF16 pattern of letters

Encoding | Match Length | Time
--- | --- | ---
UTF-16LE | + | 1m 33s
U_EMAIL | + | 0.056s
UTF-16LE | {1,64} | 0.25s
UTF-16LE | {1,256} | 0.55s
U_EMAIL | {1,64} | 0.25s

## UTF8 pattern of `aaa@aaaaaaaaa...`

* EMAIL represents encoding for a UTF8 email pattern.

Encoding | Match Length | Time
--- | --- | ---
EMAIL | + | 1m 9s
EMAIL | {1,64} | 0.2s
EMAIL | {1,256} | 0.7s
