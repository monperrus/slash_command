# slash-command

Python reference implementation of the **Slash Command Language (SCL)** — a
minimal syntax for embedding executable commands within natural-language text.

## Install

```bash
pip install slash-command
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

Output:

```
text: 'Please '
command: 'search', args: ['quantum computing']
text: ' and then '
command: 'exit', args: []
```

## Argument forms

| Form | Example | `args` |
|------|---------|--------|
| No-argument | `/exit` | `[]` |
| Raw | `/search python async` | `["python async"]` |
| Quoted | `/tag "foo" "bar"` | `["foo", "bar"]` |

Parsing is total — it never raises. A `/` that is not at a word boundary, or
not followed by a letter, is returned as plain text.

## Specification

See [RFC.md](https://github.com/monperrus/slash-rfc/blob/main/README.md) for
the full grammar, normative algorithm, and conformance criteria.
