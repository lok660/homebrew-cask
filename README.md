# homebrew-cask

A personal Homebrew Cask third-party tap that hosts macOS applications not available in (or removed from) the official [homebrew-cask](https://github.com/Homebrew/homebrew-cask).

## Usage

### 1. Add the tap

```bash
brew tap lok660/cask
```

### 2. Install a cask

Once the tap is added, you can install casks just like the official ones:

```bash
brew install --cask <cask-name>
```

Examples:

```bash
brew install --cask sogouinput   # Sogou Input Method
brew install --cask surge@5      # Surge 5
```

> If the name conflicts with an official cask, use the fully qualified path: `brew install --cask lok660/cask/<cask-name>`.

### 3. Upgrade & uninstall

```bash
brew update                          # Update all taps
brew upgrade --cask <cask-name>      # Upgrade a cask
brew uninstall --cask <cask-name>    # Uninstall a cask
brew untap lok660/cask               # Remove this tap
```

## Available Casks

| Name | Description |
| --- | --- |
| `sogouinput` | Sogou Input Method |
| `surge@5`    | Surge 5 — network toolbox |

## License

[BSD 2-Clause License](https://github.com/Homebrew/homebrew-cask/blob/master/LICENSE)
