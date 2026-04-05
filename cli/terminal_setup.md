# Terminal Setup — Quick Start

> Sets up: **Oh My Zsh** + **Oh My Posh** + **fzf / eza / bat / ripgrep / fd / btop** + aliases

---

## WSL (Ubuntu)

### 1. Install Zsh & set as default
```bash
sudo apt update && sudo apt install -y zsh curl git
chsh -s $(which zsh)
# Log out and back in
```

### 2. Install Homebrew
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"
```

### 3. Install Oh My Zsh
```bash
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

### 4. Install Oh My Posh
```bash
brew install jandedobbeleer/oh-my-posh/oh-my-posh
mkdir -p ~/themes
# Copy your agnoster.omp.json into ~/themes/
# Or grab a starter: https://ohmyposh.dev/docs/themes
```

### 5. Install CLI tools
```bash
brew install eza bat fd ripgrep fzf btop zsh-autosuggestions zsh-syntax-highlighting
```

### 6. Drop in .zshrc
```bash
cp your-zshrc ~/.zshrc
source ~/.zshrc
```

---

## Mac

### 1. Install Homebrew (if not already)
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

### 2. Install Zsh tools
```bash
brew install zsh   # macOS ships zsh but brew's is newer
```

### 3. Install Oh My Zsh
```bash
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

### 4. Install Oh My Posh
```bash
brew install jandedobbeleer/oh-my-posh/oh-my-posh
mkdir -p ~/themes
# Copy your agnoster.omp.json into ~/themes/
```

### 5. Install CLI tools
```bash
brew install eza bat fd ripgrep fzf btop zsh-autosuggestions zsh-syntax-highlighting
```

### 6. Drop in .zshrc
> On Mac, brew paths differ — update these two lines in your `.zshrc`:
```zsh
# Replace linuxbrew paths with:
eval "$(/opt/homebrew/bin/brew shellenv)"          # Apple Silicon
# eval "$(/usr/local/bin/brew shellenv)"           # Intel Mac

source /opt/homebrew/share/zsh-autosuggestions/zsh-autosuggestions.zsh
source /opt/homebrew/share/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh
```

```bash
cp your-zshrc ~/.zshrc
source ~/.zshrc
```

---

## Install a Nerd Font (required for icons)

Icons in eza and oh-my-posh need a patched font.

```bash
brew install --cask font-jetbrains-mono-nerd-font
# Then set your terminal font to "JetBrainsMono Nerd Font"
```

> **WSL**: Set the font in Windows Terminal → Settings → your WSL profile → Font face.  
> **Mac**: Set in iTerm2 → Preferences → Profiles → Text → Font.

---

## Recommended Terminals

| Platform | Terminal |
|---|---|
| WSL | Windows Terminal (free, Microsoft Store) |
| Mac | iTerm2 or Ghostty |

---

## Verify everything works

```bash
eza --icons          # icons visible?
bat ~/.zshrc         # syntax highlighted?
fzf                  # fuzzy finder opens?
btop                 # resource monitor?
echo "test" | rg te  # ripgrep works?
```