```markdown
# multiFSPBWT
**Multi-level Fuzzy Succinct Panel BWT for Ultra-long IBD Segment Detection**

An efficient implementation of Fuzzy Succinct Panel BWT (multi-level FSPBWT) designed for ultra-long haplotype matching queries on large genomic reference panels. It supports both **in-panel** and **out-of-panel** query modes, making it ideal for IBD segment detection, ancestry inference, and privacy-attack evaluation.

Currently supports **B = 64** and **B = 128** block sizes (64-bit and 128-bit integer implementations).

## Features

- Fuzzy-match-aware Succinct Panel BWT construction and querying
- Ultra-long exact + fuzzy matching (default ≥ 1500–3000 bp)
- Seamless in-panel / out-of-panel query switching
- Automatic selection of 64-bit or 128-bit backend based on `-B`
- Fully static binary – zero external dependencies
- Detailed runtime statistics automatically saved to disk

## Build Requirements

- CMake ≥ 3.28
- C++14-compatible compiler (GCC ≥ 9 or Clang ≥ 10 recommended)
- Linux / macOS / WSL2

### Build Instructions

```bash
git clone https://github.com/yourname/multiFSPBWT.git
cd multiFSPBWT
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make          # Linux/macOS
```

The build produces a single static executable: `multiFSPBWT`

## Input File Format (MACS format)

### 1. Panel file (`-i`)
One individual per line, columns are variant sites encoded as 0/1 (missing = 9). Sample ID in the first column is optional.

```
HGDP00001 0 1 0 0 1 1 0 1 ...
HGDP00002 0 0 1 1 0 1 1 0 ...
...
```

### 2. Query file (required only for out-of-panel queries, `-q`)
Single line containing the query haplotype:

```
query_sample 0 1 0 1 1 0 0 1 ...
```

## Usage

```bash
./multiFSPBWT -i <panel> [-q <query>] -o <output> -t <in/out> [-B 64/128] [-f F] [-l length]
```

### Command-line Options

| Option | Required | Description                                    | Default      |
|--------|----------|------------------------------------------------|--------------|
| `-i`   | Yes      | Input panel file (MACS format)                 | `out`        |
| `-o`   | No       | Output file for matches                        | `<input>.out`|
| `-q`   | No       | Query haplotype file (out-of-panel only)       | `out.query`  |
| `-t`   | No       | Query mode: `in` (in-panel) or `out` (out-of-panel) | `out`   |
| `-B`   | No       | Block size (64 or 128)                         | `64`         |
| `-f`   | No       | F value (fuzziness level, T = 2^F)             | `1`          |
| `-l`   | No       | Minimum match length to report (bp)            | `1500`       |
| `-h`   | No       | Show help message                              | -            |

All flags are case-insensitive (`-I`, `-O`, `-B`, etc. also work).

### Examples

```bash
# In-panel query (B=64, minimum length 1800 bp)
./multiFSPBWT -i panel.macs -t in -l 1800 -o result_in.txt

# Out-of-panel query (B=128, F=2, minimum length 2000 bp)
./multiFSPBWT -i panel.macs -q query.macs -t out -B 128 -f 2 -l 2000 -o result_out.txt

# Quick run with defaults
./multiFSPBWT -i mypanel.macs
```

## Output

1. **Main result file** (`-o`): All matches longer than the specified threshold.
2. **Statistics file** (auto-generated):  
   Filename pattern:
   ```
   <input_filename>_b64_f1_l1500_in
   <input_filename>_b128_f2_l2000_out
   ```
   Contains panel size, construction time, peak memory, number of matches, average/max length, etc.


## License

MIT License

## Author

Cui
Email: 1971284185@qq.com
