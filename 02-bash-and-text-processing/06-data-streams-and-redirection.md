# Data Streams & Redirection (`stdin`, `stdout`, `stderr`, `tee`, `/dev/null`)

Reference guide covering Linux standard file descriptors (`0`, `1`, `2`), input/output redirection operators (`<`, `>`, `>>`, `2>`, `2>&1`, `&>`), operator ordering rules, dual-stream output with `tee`, and discarding or truncating data via `/dev/null`.

---

## 1. Standard Data Streams & File Descriptors

Every Linux process automatically opens three standard communication channels identified by numeric file descriptors:

| FD | Stream | Default Connection | Primary Use |
| :--- | :--- | :--- | :--- |
| **`0`** | **`stdin`** (Standard Input) | Keyboard | Receives input data (e.g., from files via `<` or upstream pipes `\|`) |
| **`1`** | **`stdout`** (Standard Output) | Terminal screen | Emits normal program output |
| **`2`** | **`stderr`** (Standard Error) | Terminal screen | Emits diagnostic messages, warnings, and errors separately from `stdout` |

---

## 2. Input & Output Redirection Operators

| Operator | Syntax Example | Behavior |
| :--- | :--- | :--- |
| **`<`** | `wc -l < input.txt` | Connect a file to `stdin` (reads raw stream without passing filename arguments) |
| **`<< 'EOF'`** | `cat > input.txt << 'EOF'` | Here-document feeding literal multi-line text to `stdin` (single quotes prevent `$VAR` expansion) |
| **`>`** | `echo "text" > report.txt` | Redirect `stdout` to a file, **overwriting** (truncating) existing content |
| **`>>`** | `echo "more" >> report.txt` | Redirect `stdout` to a file, **appending** to existing content |
| **`2>`** | `ls input.txt missing.txt 2> errors.log` | Redirect **`stderr` only** to a file while keeping `stdout` on screen (or routed separately) |
| **`> file 2>&1`** | `ls input.txt missing.txt > combined.log 2>&1` | Redirect `stdout` to `combined.log`, then point `stderr` (`2`) to the **same target** as `stdout` (`&1`) |
| **`&>`** | `ls report.txt absent.txt &> shorthand.log` | Bash shorthand combining both `stdout` and `stderr` into the same file (equivalent to `> file 2>&1`) |

* **Why operator order matters:** `cmd > combined.log 2>&1` works because the shell first redirects `fd 1` to `combined.log`, then redirects `fd 2` to wherever `fd 1` currently points (`combined.log`). Reversing them (`2>&1 > combined.log`) sends `stderr` to the terminal before `fd 1` is redirected to the file.

---

## 3. Stream Splitting & Appending with `tee`

Unlike `>`, which silences terminal output, `tee` reads from `stdin` and writes simultaneously to both `stdout` and one or more files.

| Command | Description |
| :--- | :--- |
| `sort -r input.txt \| tee sorted.txt` | Print reverse-sorted output to screen **and** save (overwrite) it to `sorted.txt` |
| `echo "delta" \| tee -a sorted.txt` | Append (`-a`) new line to `sorted.txt` while also displaying it on screen |
| `ls -l . missing-dir 2> /dev/null \| tee visible-listing.log` | Silence `stderr` first (`2> /dev/null`), then display and save only clean `stdout` via `tee` |

---

## 4. Discarding Output & Truncating Files (`/dev/null`)

`/dev/null` is a special virtual device ("bit bucket") that silently discards anything written to it and immediately returns End-Of-File (EOF) when read.

| Command | Description |
| :--- | :--- |
| `ls -l . missing-directory 2> /dev/null` | Discard error messages completely while keeping valid directory listings visible |
| `cat /dev/null > scratch.log` | Empty (truncate to `0` bytes) an active log file without deleting it or breaking open file descriptors |

---

## 5. End-to-End Log Separation & Cleanup Pattern

    # 1. Separate valid output from error diagnostics
    ls -l input.txt missing.txt > listing.log 2> errors.log

    # 2. Capture both streams together for incident troubleshooting
    ls -l input.txt missing.txt > combined.log 2>&1

    # 3. Filter out noise while auditing live stdout
    ls -l . missing-directory 2> /dev/null | tee visible-listing.log
