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
| `jk`, `kj` | Return to normal mode |
| `Ctrl+t` | Focus the terminal |

### Normal mode

| Keys | Action |
| --- | --- |
| `Space h/j/k/l` | Focus the editor group to the left/below/above/right |
| `Space v` | Split editor |
| `Space H` | Split editor down |
| `Space w` or `Space q` | Close active editor |
| `Shift+j` / `Shift+k` | Previous / next buffer |
| `Space f f` | Quick Open |
| `Space f g` | Find in files |
| `Space f s` | Go to symbol in the current file |
| `Space f w` | Show all workspace symbols |
| `Space o` / `Space i` | Navigate back / forward |
| `Space s` | Save |
| `g D` | Peek definition |
| `g r` | Go to references |
| `g i` | Go to implementation |
| `Space r` | Rename symbol |
| `Space c a` | Quick Fix / code actions |
| `[ d` / `] d` | Previous / next diagnostic |
| `Space d` | Show hover information |
| `Space x` | Show Problems panel |
| `Space /` | Toggle line comment |
| `Space m` | Format document |
| `Space g g` | Open Source Control |
| `Space t` | Focus the terminal |
| `Space p` | Command Palette |
| `Space e` | Toggle primary sidebar |
| `Space b` | Toggle auxiliary bar |

### Visual mode

| Keys | Action |
| --- | --- |
| `<` / `>` | Outdent / indent and keep the selection |
| `p` | Paste without replacing the unnamed register |
| `Space v` | Split editor |
| `Space h` | Split editor down |
| `Space q` | Close active editor |
| `Space e` | Toggle primary sidebar |
| `Space p` | Command Palette |

## Notes

- System clipboard, incremental search, search highlighting, EasyMotion, surround, visual-star search, highlighted yank, and Ctrl-key handling are enabled.
- VSCodeVim owns most Ctrl keys, except `Ctrl+a` and `Ctrl+f`, which remain available to VS Code.
