# SSD Sustained Write Speed Test

Sustained write speed test for an SSD, written in Swift and Rust.

## Building

On macOS (Swift):

```bash
cd mac && make
```

On Windows (Rust); the program is then `target\release\ssd-write-test.exe`:

```bash
cd win && make
```

## Usage

```bash
./ssd_write_test [options]
```

### Options

- `-d, --directory <path>` - Target directory (default: current directory)
- `-r, --ratio <0.0-1.0>` - Size ratio of available space to use (default: 1.0)
- `-c, --chunk-size <bytes>` - Chunk size in bytes (default: 10485760 = 10MB)
- `-o, --output <file>` - Output CSV file (default: result.csv)
- `-v, --verify` - Enable data verification (default: disabled)
- `-h, --help` - Show help message

### Examples

Test with default settings (write-only test):
```bash
./ssd_write_test
```

Test with read verification:
```bash
./ssd_write_test -v
```

Test with 50% of available space and 50 MB chunks:
```bash
./ssd_write_test -r 0.5 -c 52428800
```

Test on external drive with verification:
```bash
./ssd_write_test -d /Volumes/Untitled -v
```

## Requirements

- macOS with the Swift compiler (install via `xcode-select --install`), or
- Windows with [Rust](https://www.rust-lang.org/tools/install) and `make`
