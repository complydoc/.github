<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/complydoc/complydoc/main/.github/images/logo-dark.svg">
    <img alt="complydoc" src="https://raw.githubusercontent.com/complydoc/complydoc/main/.github/images/logo-light.svg" width="36%">
  </picture>

  <h3>Get document loading right.</h3>

  <p>
    <a href="https://pypi.org/project/complydoc/"><img src="https://img.shields.io/pypi/v/complydoc?color=56b4e0&cacheSeconds=3600" alt="PyPI version"></a>
    <a href="https://pypi.org/project/complydoc/"><img src="https://img.shields.io/pypi/pyversions/complydoc?color=56b4e0&cacheSeconds=3600" alt="Python versions"></a>
    <a href="https://github.com/complydoc/complydoc/actions/workflows/checks.yml"><img src="https://github.com/complydoc/complydoc/actions/workflows/checks.yml/badge.svg?branch=main" alt="Tests"></a>
    <a href="https://complydoc.io/docs/"><img src="https://img.shields.io/badge/docs-complydoc-56b4e0" alt="Documentation"></a>
    <a href="https://opensource.org/licenses/MIT"><img src="https://img.shields.io/badge/license-MIT-56b4e0" alt="License"></a>
  </p>
</div>

complydoc reads each page of a document with the cheapest reader that keeps it, masks personal and financial details, takes out instructions hidden from the reader, and traces every step to your model. It runs on your machine and is MIT licensed.

```bash
uv tool install complydoc     # or: pip install complydoc
```

```python
import complydoc as cd

doc = cd.load("contract.pdf")
doc.text       # what your model gets
doc.masked     # how many values were masked
doc.removed    # hidden passages taken out
doc.verdict    # ready, careful or stop
```

It works on its own, beside LangChain, LlamaIndex and other loaders, and as an [MCP server](https://complydoc.io/docs/guides/assistant-mcp/) for Claude, Cursor, VS Code and other assistants.

**Repositories**

- [`complydoc`](https://github.com/complydoc/complydoc): the Python library, command line and MCP server
- [`complydoc4j`](https://github.com/complydoc/complydoc4j): complydoc for Java, with LangChain4j pipeline traces
- [`playground`](https://github.com/complydoc/playground): runnable examples on sample documents

**Learn more**

- [Website](https://complydoc.io/) and [benchmarks](https://complydoc.io/benchmarks/)
- [Documentation](https://complydoc.io/docs/)
- [Changelog](https://github.com/complydoc/complydoc/blob/main/CHANGELOG.md)
- [Issues](https://github.com/complydoc/complydoc/issues) and [discussions](https://github.com/complydoc/complydoc/discussions)
