# desktop-dedupe

This project is licensed under the GNU General Public License v3.0 — see the LICENSE file for details.
___________________________________________________________________________________________________________________________________________________________

Duplicate file detection and deduplication tool for desktop systems.

## Features

- Scan filesystem for duplicate files
- Multiple hashing algorithms support
- MIME type detection
- SQLite-based storage
- Configurable rules and scoring
- Dry-run simulation mode
- Batch processing with cleanup

## Documentation

See [docs/](docs/) directory for detailed documentation.

## Quick Start

```bash
./src/cli.sh scan --config conf/config.example.yaml
```

## Requirements

- Bash
- Python 3.8+
- SQLite3

## License

See [LICENSE](LICENSE) file.
