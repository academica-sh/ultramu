# UltraMu

Native C++23 companion app and CLI for **UltraKernel** and **Inkling 2 Mini μLTRA**.

## Install

### macOS (Apple Silicon M1–M4)
Download the Apple-notarized **`UltraMu-arm64.dmg`** from [Releases](https://github.com/academica-sh/ultramu/releases/latest) or install via Homebrew:

```sh
brew install academica-sh/tap/ultramu
ultramu run inkling-2-mini-ultra
```

Or install the macOS app via Homebrew Cask:

```sh
brew install --cask academica-sh/tap/ultramu
```

### Linux (AMD Instinct & Radeon)

```sh
curl -fsSL https://ultra.mu/install.sh | sh
ultramu run inkling-2-mini-ultra
```

More details and measured benchmarks at [ultra.mu](https://ultra.mu).
