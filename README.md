# cut-csv-haskel: High-Performance CSV Splitting

`haskel_split` is a production-grade utility designed for ultra-fast splitting of massive CSV files. It is specifically optimized for scenarios like preparing multi-gigabyte data for ingestion into warehouses like **Snowflake**, where parallel loading from multiple chunks significantly speeds up the process.

## Why use this?

*   **Snowflake Optimized**: Dividing a single 100GB+ file into 100MB-250MB chunks allows Snowflake (and other cloud warehouses) to ingest data concurrently using multiple compute nodes.
*   **Memory Efficiency**: Uses **Memory Mapping (mmap)** to handle files larger than available RAM without crashing or slowing down.
*   **Record Integrity**: Unlike standard line splitters (`split -l`), this tool is **CSV-aware**. It guarantees that splits occur only at record boundaries, correctly handling complex CSV features like:
    *   Newlines within quoted fields.
    *   Escaped quotes.
    *   Custom delimiters.
*   **Zero Copy / Fast Search**: The Haskell implementation is optimized using high-performance `ByteString` operations and a single-pass boundary detection algorithm.

## Performance (2.1GB Test File)

| Benchmark | `haskel_split` |
| :--- | :---: |
| **Elapsed Time** | **1.28s** |
| **Memory usage** | Mapped |

## Installation

Ensure you have GHC and Cabal installed.

```bash
cd cut_csv_haskel
cabal build
```

The binary `haskel_split` will be located in the Cabal build directory.

## Usage

```bash
haskel_split -I input.csv -M 250M -D 44 -O ./output_dir -H INT
```

### Options:
*   `-I`, `--input`: Path to the source CSV file.
*   `-M`, `--max_size`: Target size for each chunk (e.g., `100M`, `1G`).
*   `-D`, `--delimiter`: ASCII code for the delimiter (e.g., `44` for comma, `31` for Unit Separator).
*   `-O`, `--output_dir`: Directory where chunks (prefixed with `x00...`) will be saved.
*   `-H`, `--hint`: Type clue for the first field. **Note: Currently, only `INT` is supported.** This significantly speeds up record boundary detection by allowing the tool to quickly skip false-positive newlines inside quoted fields.
*   `-G`, `--gzip`: (Optional) External program to compress chunks after splitting (e.g., `gzip` or `pigz`).

## Support & Donations

Donations are welcome to support the maintenance and further development of this tool:
*   **BTC**: `33WyU1i2W6mCKn4QkJSwkEGvTXYEEjBc7T`
*   **USDT (TRC20)**: `TMsz9uDjd7zs9nET8E3qxtuBACgfka3fb9`

Professional support and custom development are available at **$150/hr**. Please contact the author at **sergey@klarigon.com** for inquiries.

## License

(c) 2026 by Sergey Rogachov <sergey@klarigon.com>
Licensed under **Creative Commons Attribution 4.0 International License**.
See [LICENSE](./LICENSE) for details.
