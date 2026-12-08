# vinoc: the Vinoc Omni command line

`vinoc` keeps your Vinoc Omni flows in git: pull them as YAML, validate offline with the same rules as the API, diff, push, publish and roll back, from your laptop or from CI.

This repository holds the **releases** (binaries and checksums). Full guide: https://omni.vinoc.mx/docs/cauce/flows-as-code/

## Install

Each release ships `vinoc-linux-amd64`, `vinoc-linux-arm64`, `vinoc-darwin-arm64` (macOS, Apple silicon) and `SHA256SUMS`.

```bash
# Linux x86-64 (use vinoc-linux-arm64 or vinoc-darwin-arm64 as needed)
curl -fsSLO https://github.com/vinocmx/vinoc-cli/releases/latest/download/vinoc-linux-amd64
curl -fsSLO https://github.com/vinocmx/vinoc-cli/releases/latest/download/SHA256SUMS
sha256sum --check --ignore-missing SHA256SUMS   # macOS: shasum -a 256 --check --ignore-missing SHA256SUMS
chmod +x vinoc-linux-amd64 && sudo mv vinoc-linux-amd64 /usr/local/bin/vinoc
vinoc --version
```

## Quick start

```bash
vinoc login --company AC... --key-sid SK...   # the secret is asked for, never passed as an argument
vinoc flows pull all                          # writes flows/<name>.flow.yaml
vinoc flows validate flows/                   # offline, same rules as the API
vinoc flows push flows/ && vinoc flows publish <name>
```

In CI, skip `login` and set `VINOC_COMPANY_ID`, `VINOC_KEY_SID` and `VINOC_KEY_SECRET`. Create an API key in the Vinoc Omni console under **Developers → API keys**.

## License

MIT (see [LICENSE](LICENSE)).
