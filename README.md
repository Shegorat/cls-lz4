# cls-lz4

**cls-lz4** is an implementation of the LZ4 algorithm for FreeArc, based on **LZ4 v1.10.0**  
https://github.com/lz4/lz4

---

## Options

| Parameter | Description |
|------------|------------|
| `m=<mode>` | Compression mode: `default`, `hc` (default: `default`) |
| `l=<level>` | Compression level for `hc` mode `[2..12]` (default: `9`) |
| `b=<block_size>` | Block size used for compression (default: `2mb`) |


### Notes

- Parameters can be specified without the `=` separator.
- For best results, adjust `block_size` according to available RAM.

---

## Memory Requirements

Requires: `2 × block_size + 64 KB`

---

## Support the Project

[![Support on Patreon](https://c5.patreon.com/external/logo/become_a_patron_button.png)](https://www.patreon.com/Shegorat)

If you find this project useful, consider supporting development on Patreon.

