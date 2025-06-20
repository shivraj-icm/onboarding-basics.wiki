**Vim Keybindings Reference**

A comprehensive list of essential Vim keybindings organized by mode. Use this as a quick reference when developing industry‑level projects.

---

## 1. Modes

- **Normal mode** (default): Navigate, edit, and manipulate text.
- **Insert mode**: Insert and edit text.
- **Visual mode**: Select text.
- **Visual Block mode**: Select rectangular blocks.
- **Command‑line mode**: Execute Ex commands (e.g., `:w`, `:s`).

---

## 2. Normal Mode

| Keys           | Action                                         |
|---------------:|:-----------------------------------------------|
| `h`, `j`, `k`, `l` | Left, down, up, right                     |
| `w`, `W`         | Jump to next word (alphanumeric/non‑alphanumeric) |
| `b`, `B`         | Jump back to word                            |
| `e`, `E`         | Jump to end of word                          |
| `0`, `^`         | Start of line                                |
| `$`              | End of line                                  |
| `gg`, `G`        | Top of file / bottom of file                 |
| `:` + `<line>` + `⏎` | Go to specific line                     |
| `zz`, `zt`, `zb` | Scroll current line to center/top/bottom     |

### 2.1 Editing

| Keys             | Action                                         |
|-----------------:|:-----------------------------------------------|
| `i`, `I`         | Insert before cursor / at first non‑blank      |
| `a`, `A`         | Append after cursor / at end of line           |
| `o`, `O`         | Open new line below/above and insert           |
| `x`, `X`         | Delete character under/before cursor           |
| `dd`             | Delete (cut) current line                      |
| `dw`, `d$`, `d^` | Delete word / to end / to first non‑blank      |
| `dgg`, `dG`      | Delete to top / to bottom                      |
| `cc`             | Change (replace) entire line                   |
| `cw`, `c$`, `c^` | Change word / to end / to first non‑blank      |
| `yy`             | Yank (copy) current line                       |
| `yw`, `y$`, `y^` | Yank word / to end / to first non‑blank        |
| `p`, `P`         | Paste after / before cursor                    |
| `.`              | Repeat last change                             |
| `u`              | Undo                                          |
| `<C‑r>`          | Redo                                          |

### 2.2 Search & Replace

| Keys             | Action                                         |
|-----------------:|:-----------------------------------------------|
| `/` + `<pattern>` + `⏎`  | Search forward                            |
| `?` + `<pattern>` + `⏎`  | Search backward                           |
| `n`, `N`         | Next / previous match                         |
| `:%s/old/new/g`  | Replace all occurrences in file               |
| `:s/old/new/g`   | Replace in current line                       |
| `:noh`           | Clear search highlight                        |

### 2.3 Windows & Tabs

| Keys               | Action                                      |
|-------------------:|:--------------------------------------------|
| `:split` (`:sp`)   | Horizontal split                             |
| `:vsplit` (`:vs`)  | Vertical split                               |
| `<C‑w> w`          | Rotate windows                               |
| `<C‑w> h/j/k/l`    | Move to left/down/up/right split             |
| `<C‑w> =`          | Make splits equal size                       |
| `:tabnew [file]`   | Open file in new tab                         |
| `gt` / `gT`        | Next tab / previous tab                      |
| `:tabclose`        | Close current tab                            |

### 2.4 Registers & Marks

| Keys                | Action                                     |
|--------------------:|:-------------------------------------------|
| `"xy{motion}`      | Use register `x` for yank/delete/change    |
| `p` / `P`           | Paste from default register (`"0`)        |
| `ma`, `mb` ...      | Set mark `a`, `b`, … at cursor             |
| `` `a``, `'a`       | Jump to mark `a` (exact / line start)      |
| `` `` ``            | Jump back to last position                 |

### 2.5 Macros

| Keys            | Action                                       |
|----------------:|:---------------------------------------------|
| `q{register}`   | Start recording into register                |
| `q`             | Stop recording                               |
| `@{register}`  | Replay macro                                |
| `@@`            | Replay last used macro                       |

---

## 3. Insert Mode

| Keys            | Action                                       |
|----------------:|:---------------------------------------------|
| `<Esc>`          | Return to Normal mode                        |
| `<C‑o>`          | Execute one Normal‑mode command              |
| `<C‑w>`          | Delete previous word                         |
| `<C‑u>`          | Delete to start of line                      |
| `<C‑h>`          | Delete previous character                    |
| `<C‑n>`, `<C‑p>` | Next / previous completion                   |

---

## 4. Visual & Visual‑Block Modes

| Keys              | Action                                     |
|------------------:|:-------------------------------------------|
| `v`, `V`, `<C‑v>` | Enter char / line / block visual mode      |
| `o`               | Move to other end of selection             |
| `y`, `d`, `c`     | Yank / delete / change selection           |
| `>`, `<`          | Indent / unindent selection                |
| `~`               | Swap case of selection                     |
| `I` / `A`         | Insert at start / end of each selected line|

---

## 5. Command‑Line Mode

| Keys             | Action                                     |
|-----------------:|:-------------------------------------------|
| `:`              | Enter Command‑line mode                    |
| `<Up>` / `<Down>`| Browse command history                     |
| `<Tab>`          | Command‑ and filename‑completion           |
| `<C‑c>`          | Cancel command                             |

---

## 6. Folding

| Keys             | Action                                     |
|-----------------:|:-------------------------------------------|
| `zc`, `zo`       | Close / open fold                          |
| `zC`, `zO`       | Recursively close / open folds             |
| `za`             | Toggle fold                                |
| `zr`, `zm`      | Reduce / increase folding level            |

---

## 7. Formatting & Navigation

| Keys             | Action                                     |
|-----------------:|:-------------------------------------------|
| `gg=G`           | Auto‑indent entire file                     |
| `==`             | Auto‑indent current line                    |
| `m` + `{char}`   | Set a mark                                  |
| `'` + `{char}`   | Jump to start of marked line               |

---

*Keep this reference handy, and customize your `.vimrc` mappings to tailor Vim to your workflow!*
