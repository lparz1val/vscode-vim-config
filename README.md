# VS Code Vim configuration

My personal [VSCodeVim](https://marketplace.visualstudio.com/items?itemName=vscodevim.vim) configuration and keybindings.

## Install

1. Install the VSCodeVim extension (`vscodevim.vim`).
2. Open **Preferences: Open User Settings (JSON)** from the Command Palette.
3. Merge the properties from [`settings.json`](./settings.json) into the top-level object in your VS Code `settings.json`.

The leader key is `Space`.

## Keybindings

### Insert mode

| Keys | Action |
| --- | --- |
| `kk`, `kj`, `jk`, `jj` | Return to normal mode |
| `Ctrl+t` | Focus the terminal |

### Normal mode

| Keys | Action |
| --- | --- |
| `Space h/j/k/l` | Focus the editor group to the left/below/above/right |
| `Space v` | Split editor |
| `Space H` | Split editor down |
| `Space w` or `Space q` | Close active editor |
| `Shift+j` / `Shift+k` | Previous / next buffer |
| `Space f` | Quick Open |
| `Space s` | Save |
| `Space a` | Quick Fix |
| `Space t` | Focus the terminal |
| `g h` | Show definition preview hover |
| `Space p` | Command Palette |
| `Space e` | Toggle primary sidebar |
| `Space b` | Toggle auxiliary bar |

### Visual mode

| Keys | Action |
| --- | --- |
| `<` / `>` | Outdent / indent selected lines |
| `Space v` | Split editor |
| `Space h` | Split editor down |
| `Space q` | Close active editor |
| `Space e` | Toggle primary sidebar |
| `Space p` | Command Palette |

## Notes

- System clipboard, incremental search, search highlighting, EasyMotion, and Ctrl-key handling are enabled.
- VSCodeVim owns most Ctrl keys, except `Ctrl+a` and `Ctrl+f`, which remain available to VS Code.
