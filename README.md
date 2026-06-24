# slash_command

Python implementation of the **Slash Command Language (SCL)** — a minimal
syntax for embedding executable commands within natural-language text.

[![PyPI](https://img.shields.io/pypi/v/slash-command)](https://pypi.org/project/slash-command/)

See the [SCL specification](https://github.com/monperrus/slash_command) for the full
grammar, normative algorithm, and conformance criteria.

## Install

```bash
pip install slash_command
```

## Usage

```python
from slash_command import parse, Text, Command

doc = parse('Please /search "quantum computing" and then /exit')

for segment in doc:
    if isinstance(segment, Command):
        print(f"command: {segment.name!r}, args: {segment.args}")
    else:
        print(f"text: {segment.content!r}")
```

