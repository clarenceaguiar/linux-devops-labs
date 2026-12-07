# Command Sequences, Exit Codes & Data Pipelines

Reference guide covering shell exit statuses (`$?`), conditional execution control operators (`;`, `&&`, `||`), stream teeing (`tee`), and multi-stage text-processing pipelines (`grep`, `cut`, `sort`, `uniq`, `wc`).

---

## 1. Exit Statuses & Conditional Tests (`test` & `$?`)

Every Linux command returns a numeric **exit status** upon completion: `0` signals success, while any non-zero value (`1–255`) signals failure or a false condition.

| Command | Description |
| :--- | :--- |
| `test -f events.csv` | Check if `events.csv` exists and is a regular file (returns `0` if true, `1` if false) |
| `echo $?` | Print the exit status of the most recently executed foreground command |
| `if test -f events.csv; then echo "ready"; else echo "missing"; fi` | Inline conditional branching based on command exit code |
| `cmp file1 file2` | Byte-by-byte file comparison returning exit status `0` if identical (silent on match) |

---

## 2. Command Sequencing & Control Operators

| Operator | Syntax | Execution Behavior |
| :--- | :--- | :--- |
| **`;` (Sequential)** | `cmd1 ; cmd2` | Run `cmd2` unconditionally after `cmd1` finishes, regardless of `cmd1`'s exit status |
| **`&&` (Logical AND)** | `cmd1 && cmd2` | Run `cmd2` **only if** `cmd1` succeeds (exit status `0`) |
| **`\|\|` (Logical OR)** | `cmd1 \|\| cmd2` | Run `cmd2` **only if** `cmd1` fails (non-zero exit status) |
| **`&&` + `\|\|` Guard** | `test -f events.csv && cp events.csv working.csv \|\| echo "Failed"` | Execute guarded action on success, or trigger fallback error handler on failure |

---

## 3. Stream Splitting & Text-Processing Pipelines (`|`)

Pipelines (`|`) connect the `stdout` of one command directly into the `stdin` of the next, forming modular data transformation stages without temporary files.

| Command | Description |
| :--- | :--- |
| `grep ',ERROR,' events.csv` | Filter lines matching a pattern directly from a file (avoids unnecessary `cat` process) |
| `grep ',ERROR,' events.csv \| wc -l` | Count (`-l`) the total number of matching lines |
| `grep ',ERROR,' events.csv \| tee error-events.csv \| wc -l > error-count.txt` | Branch stream with `tee` to save filtered records to disk while simultaneously counting lines downstream |
| `cut -d, -f1 events.csv` | Extract field `1` using comma (`,`) as the column delimiter (`-d,`) |
| `cut -d, -f1,2 events.csv` | Extract multiple comma-separated fields (`1` and `2`) |
| `sort` | Sort lines alphabetically (required prerequisite before deduplicating with `uniq`) |
| `uniq -c` | Collapse adjacent identical lines and prefix each group with its occurrence count (`-c`) |
| `sort -k1,1nr` | Sort numerically (`-n`) in reverse/descending order (`-r`) using column 1 (`-k1,1`) |

---

## 4. End-to-End Log Frequency Pipeline Pattern

Combining field extraction, alphabetical grouping, frequency counting, and descending numeric sorting:

    cut -d, -f1 events.csv | sort | uniq -c | sort -k1,1nr > service-frequency.txt

* **Stage 1 (`cut -d, -f1`):** Isolates the service name column from CSV records.
* **Stage 2 (`sort`):** Groups identical service names together so `uniq` can detect all duplicates.
* **Stage 3 (`uniq -c`):** Counts consecutive occurrences of each service.
* **Stage 4 (`sort -k1,1nr`):** Ranks services from highest frequency to lowest.
