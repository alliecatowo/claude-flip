# Contributing to claude-flip

Thanks for your interest in claude-flip! Contributions of all sizes are welcome.

## Before you start

- **Open an issue first** for anything bigger than a small fix, so we can agree on the approach before you put in the work.
- **Keep pull requests small and focused.** One change per PR is much easier to review.
- **Use [Conventional Commits](https://www.conventionalcommits.org/)** for commit messages and PR titles, e.g. `fix: handle empty input` or `feat: add export command`.
- **Be kind.** This project follows the [Code of Conduct](CODE_OF_CONDUCT.md).
- **Security issues:** please don't open a public issue. See [SECURITY.md](SECURITY.md).

## Development

You need Python 3 (CI uses 3.13). Building the Flipper app needs [`ufbt`](https://github.com/flipperdevices/flipperzero-ufbt) and a Flipper Zero.

```sh
python -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
python -m pytest                          # no hardware needed
cd flipper_app && ufbt launch && cd ..    # build and launch the Flipper app over USB
```

CI (`.github/workflows/ci.yml`) runs `python -m compileall -q scripts tests`, `python -m pytest -q` and checks that every tracked JSON file parses (`jq empty`). Hardware probes in `tests/hardware/` need a real Flipper and are run by hand; mention in your PR if you tested on hardware.

## License

By contributing, you agree that your contributions will be licensed under the MIT License, the same licence as the project (see [LICENSE](LICENSE)).
