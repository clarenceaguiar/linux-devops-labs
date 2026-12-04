# Vim Text Editor Essentials

Reference guide covering **Vim** operational modes, navigation shortcuts, editing/yanking commands, search-and-replace patterns, and safe exit workflows for Linux system administration and LFCS preparation.

---

## 1. Vim Core Modes

Vim is a modal editor—keys perform different actions depending on the active mode:

| Mode | How to Enter | Purpose |
| :--- | :--- | :--- |
| **Normal (Command) Mode** | Press `Esc` (default mode on startup) | Navigate files, delete, copy (yank), paste, and run operators |
| **Insert Mode** | Press `i`, `I`, `a`, `A`, `o`, or `O` | Type and edit text directly like a standard editor |
| **Visual Mode** | Press `v` (character), `V` (line), or `Ctrl + v` (block) | Highlight text blocks to copy, delete, indent, or comment |
| **Command-Line Mode** | Press `:` (or `/` for search) from Normal Mode | Save files, quit, run global search-and-replace, or configure editor options |

---

## 2. Entering Insert Mode

| Key | Action |
| :--- | :--- |
| `i` | Insert text **before** the cursor |
| `I` | Insert text at the **beginning** of the current line |
| `a` | Append text **after** the cursor |
| `A` | Append text at the **end** of the current line |
| `o` | Open a **new line below** the current line and enter Insert Mode |
| `O` | Open a **new line above** the current line and enter Insert Mode |

---

## 3. Fast Navigation (Normal Mode)

| Command | Movement |
| :--- | :--- |
| `h` / `j` / `k` / `l` | Move Left / Down / Up / Right |
| `w` / `b` | Jump forward (`w`) or backward (`b`) by one word |
| `0` / `$` | Jump to the start (`0`) or end (`$`) of the current line |
| `gg` / `G` | Jump to the **first line** (`gg`) or **last line** (`G`) of the file |
| `:42` or `42G` | Jump directly to line `42` |
| `Ctrl + d` / `Ctrl + u` | Scroll half-page down / up |

---

## 4. Editing, Copy (Yank), Paste & Undo (Normal Mode)

| Command | Action |
| :--- | :--- |
| `x` | Delete character under the cursor |
| `dd` / `3dd` | Delete (cut) the current line / delete `3` lines |
| `dw` / `d$` | Delete from cursor to end of word / end of line |
| `yy` / `3yy` | Yank (copy) the current line / copy `3` lines |
| `p` / `P` | Paste after/below cursor (`p`) or before/above cursor (`P`) |
| `u` | Undo the last change |
| `Ctrl + r` | Redo the undone change |
| `.` | Repeat the last editing command |

---

## 5. Search, Replace & View Options (Command-Line Mode)

| Command | Action |
| :--- | :--- |
| `/pattern` | Search forward for `pattern` (`n` for next match, `N` for previous match) |
| `?pattern` | Search backward for `pattern` |
| `:noh` | Clear search highlight after finding matches |
| `:%s/old/new/g` | Replace all occurrences of `old` with `new` across the entire file (`%`) |
| `:%s/old/new/gc` | Replace all occurrences with interactive confirmation (`c`) |
| `:set number` / `:set nonumber` | Show or hide line numbers |
| `:set paste` | Prevent auto-indentation issues when pasting multi-line YAML/scripts |

---

## 6. Saving & Exiting (`:`)

| Command | Action |
| :--- | :--- |
| `:w` | Write (save) changes without exiting |
| `:w /path/to/file` | Save a copy to a new file path |
| `:q` | Quit Vim (fails if there are unsaved changes) |
| `:q!` | Force quit and **discard** all unsaved changes |
| `:wq` or `:x` or `ZZ` | Save changes and exit |
| `:w !sudo tee %` | Force-save a read-only system file when you forgot to open Vim with `sudo` |
