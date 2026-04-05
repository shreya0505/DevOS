# CLI Cheatsheet

> ⚠️ **This cheatsheet is specific to the custom `.zshrc` setup documented in `terminal_setup.md`.**  
> These aliases and shortcuts **will not work** on a default terminal. They require Oh My Zsh, Oh My Posh, and the brew-installed tools (eza, bat, fd, ripgrep, fzf, btop) to be configured as described.

---

## Navigation

| Command | Action |
|---|---|
| `..` | cd .. |
| `...` | cd ../.. |
| `....` | cd ../../.. |
| `~` | cd ~ |
| `-` | cd to previous dir |
| `fcd` | fuzzy find & cd into any subdirectory |

---

## Listing (eza)

| Command | Action |
|---|---|
| `ls` | list with icons |
| `ll` | long list, hidden files, git status |
| `lt` | tree view 2 levels deep |
| `lta` | tree view including hidden files |

---

## Git

| Command | Action |
|---|---|
| `gs` | status (short) |
| `gaa` | add all |
| `gc "msg"` | commit with message |
| `gca` | amend last commit (no edit) |
| `gp` | push |
| `gpf` | force push (safe) |
| `gl` | pull |
| `glog` | pretty graph log |
| `gd` | diff unstaged |
| `gds` | diff staged |
| `gco <branch>` | checkout branch |
| `gcb <name>` | create & checkout new branch |
| `gbr` | list branches |
| `gbrd <name>` | delete branch |
| `gst` | stash |
| `gstp` | stash pop |
| `grbi HEAD~N` | interactive rebase last N commits |
| `grbc` | continue rebase |

---

## Editor & Shell Config

| Command | Action |
|---|---|
| `v` / `vi` / `vim` | open neovim |
| `zshrc` | open ~/.zshrc in nvim for editing |
| `reload` | source ~/.zshrc and confirm with ✓ |

---

## Files & Search

| Command | Action |
|---|---|
| `cat <file>` | bat (syntax highlighted) |
| `find <pattern>` | fd (fast find) |
| `grep <pattern>` | ripgrep |
| `extract <file>` | unzip any archive format |

---

## System

| Command | Action |
|---|---|
| `c` | clear |
| `q` | exit |
| `df` | disk usage (human readable) |
| `du` | size of items in current dir |
| `free` | memory usage |
| `ports` | show open ports |
| `myip` | show public IP |
| `path` | print $PATH, one entry per line |
| `top` | btop (fancy resource monitor) |
| `psg <name>` | grep running processes |
| `k9 <pid>` | kill -9 |

---

## Network

| Command | Action |
|---|---|
| `ping <host>` | ping 5 times |
| `flush-dns` | flush DNS cache |
| `serve` | HTTP server on :8080 in current dir |
| `serve 3000` | HTTP server on custom port |

---

## Bun

| Command | Action |
|---|---|
| `bi` | bun install |
| `ba <pkg>` | bun add |
| `bad <pkg>` | bun add -d (dev dep) |
| `br <script>` | bun run |
| `bx <cmd>` | bunx |
| `bd` | bun dev |

---

## Brew

| Command | Action |
|---|---|
| `brewi <pkg>` | brew install |
| `brews <term>` | brew search |
| `brewl` | list installed |
| `brup` | update + upgrade + cleanup |

---

## Functions

| Command | Action |
|---|---|
| `mkcd <dir>` | mkdir + cd in one |
| `serve [port]` | Python HTTP server (default 8080) |
| `extract <file>` | smart extract any archive |
| `topcmds` | show your 10 most-used commands |
| `fcd` | fzf-powered cd into subdirectory |

---

## fzf Keyboard Shortcuts

> Active after `eval "$(fzf --zsh)"` in your zshrc.

| Shortcut | Action |
|---|---|
| `Ctrl+R` | fuzzy search shell history |
| `Ctrl+T` | fuzzy file picker → paste path |
| `Alt+C` | fuzzy cd into subdirectory |
| `Tab` | select multiple items in fzf |
| `Esc` | cancel |

---

## Zsh Built-ins Worth Knowing

| Shortcut | Action |
|---|---|
| `Ctrl+A` | jump to start of line |
| `Ctrl+E` | jump to end of line |
| `Ctrl+W` | delete word back |
| `Ctrl+U` | clear line |
| `Ctrl+L` | clear screen |
| `Ctrl+Z` | suspend process (fg to resume) |
| `!!` | repeat last command |
| `!$` | last argument of previous command |
| `cmd + Space` | accept autosuggestion (→ arrow also works) |