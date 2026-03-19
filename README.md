# OV-Claude

Claude-based skills plugin for OpenViking.

## Installation

### Using uv (recommended)
```bash
uv pip install -e .
```

### Using uvx
```bash
uvx --with . ov-claude
```

### Using pipx (fallback)
```bash
pipx install -e .
```

### Using pip
```bash
pip install -e .
```

## Development

Install development dependencies:
```bash
uv pip install -e ".[dev]"
```

Run tests:
```bash
pytest
```

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE) for details.
