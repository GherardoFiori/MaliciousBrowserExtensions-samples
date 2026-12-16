# Security and abuse contact

This repository stores **known-malicious browser extensions** for security research and
detection-model training, as AES-256 zip archives (password `infected`), one per sample,
named by the SHA-256 of the original package. The index and tooling live in
[MaliciousBrowserExtensions](https://github.com/GherardoFiori/MaliciousBrowserExtensions).

## Reporting

- **Abuse or takedown requests**, such as a sample being used outside research:
  use **Security → Report a vulnerability** on this repository.
- **Wrong data**, such as a benign extension stored here: open an issue in
  [MaliciousBrowserExtensions](https://github.com/GherardoFiori/MaliciousBrowserExtensions/issues)
  with the extension ID, the SHA-256 and your evidence.

## Handling samples safely

Open samples only in an isolated analysis environment (a disposable VM or sandbox).
Never install them in a browser you use. Use `scripts/fetch_samples.py` from the main
repository: it verifies each sample's hash and keeps the encrypted archive unless you
pass `--extract`.
