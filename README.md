# instant-stat

Tiny cache library for build scripts.

## Why

Existing alternatives are fine, but they are heavy for small scripts. This is a lighter option.

## Features

- No network access required
- MIT licensed
- Configurable via environment variables or flags
- Case-insensitive matching option

## Getting started

```bash
pip install neat-flow-py
```

## Usage

```python
$ cat file | neat-flow-py
$ neat-flow-py file --limit 10
```

## Roadmap

- Speed up the hot path a little
- Improve error messages for common mistakes
- Add more examples to the README
- Support additional output formats

## License

MIT
