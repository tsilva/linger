<p align="center">
  <img src="logo.png" alt="Linger: a watchful ghost holding a magnifying glass" width="240">
  <br />
  <!-- repo-tagline:start -->
  <strong>🔎 Find what is lingering. Understand what must stay 👻</strong>
  <!-- repo-tagline:end -->
</p>

<p align="center">
  <a href="https://github.com/tsilva/linger/actions/workflows/ci.yml?query=branch%3Amain"><img src="https://img.shields.io/github/actions/workflow/status/tsilva/linger/ci.yml?branch=main&amp;label=CI" alt="CI workflow status on main" /></a>
  <a href="https://github.com/tsilva/linger/blob/main/pyproject.toml"><img src="https://img.shields.io/badge/Python-%E2%89%A53.11-blue" alt="Python 3.11 or newer" /></a>
  <a href="https://github.com/tsilva/linger/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue" alt="MIT license" /></a>
</p>

Linger is a read-only process monitor for macOS developers. It explains which
background processes warrant a closer look and identifies managed services
and Codex helpers that may still hold chat state.

![Linger's terminal interface showing review candidates and the selected process's scoring evidence](docs/images/linger.png)

## Try it

From the checkout, use Python 3.11 or newer with curses:

```sh
python3 -m linger --demo --once
```

The synthetic demo prints a process snapshot with labels and reasons. It runs
without macOS. On macOS, run `python3 -m linger` to open the live monitor. Use
the arrow keys to inspect a process and `?` for controls.

**REVIEW** means the process warrants inspection. Linger does not stop
processes, and it cannot yet identify completed ephemeral Codex helpers.
Use `--no-cache` to disable saved metadata.

See the [usage guide](docs/usage.md) for installation, results, launch
tracking, and JSON output. [Evidence and implementation](docs/evidence.md)
explains classifications and history. JSON may contain private paths and chat
IDs. Review it before sharing.

## License

[MIT License](LICENSE).
