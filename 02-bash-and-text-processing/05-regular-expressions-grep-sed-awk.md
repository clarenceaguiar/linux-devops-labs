# Text Processing with Regular Expressions (`grep`, `sed`, `awk`)

Reference guide covering Basic and Extended Regular Expressions (BRE/ERE), pattern filtering and extraction (`grep`), stream substitution and line-addressed editing (`sed`), and field-based filtering and metric aggregation (`awk`).

---

## 1. Regular Expression Building Blocks

| Token | Meaning | Example |
| :--- | :--- | :--- |
| `^` / `$` | Start-of-line (`^`) and end-of-line (`$`) anchors | `^Alice\|` matches lines starting with `Alice\|`; `[0-9][0-9]$` matches two trailing digits |
| `[...]` | Character class matching any single character inside | `^[ABC]` matches lines starting with `A`, `B`, or `C` |
| `[[:alnum:]]` | POSIX alphanumeric character class (`A-Z`, `a-z`, `0-9`) | `[[:alnum:]._-]+` matches email local parts cleanly across locales |
| `\|` / `(...)` | Alternation (`OR`) and grouping (requires `-E` in `grep`/`sed`) | `\|(active\|pending)\|` matches either `\|active\|` or `\|pending\|` |
| `+` / `{2,}` | Repetition quantifiers: one-or-more (`+`) and at least `N` (`{N,}`) | `\.[[:alnum:]]{2,}` matches top-level domains of 2 or more characters |

---

## 2. Pattern Matching & Extraction (`grep`)

| Command | Description |
| :--- | :--- |
| `nl -ba contacts.txt` | Number all lines (`-ba`) of a file for quick line-reference inspection |
| `grep 'active' contacts.txt` | Match substring anywhere on the line (note: also matches `inactive`) |
| `grep -E '\|(active\|pending)\|' contacts.txt` | Use Extended Regex (`-E`) with escaped literal pipes (`\|`) for exact field boundaries |
| `grep -En '\|(active\|pending)\|' contacts.txt` | Include source line numbers (`-n`) alongside matched records |
| `grep -Eo '[[:alnum:]._-]+@[[:alnum:].-]+\.[[:alnum:]]{2,}' contacts.txt` | Print **only** the matched text (`-o`) instead of the entire line (extracts clean email list) |

---

## 3. Stream Editing & Substitutions (`sed`)

`sed` reads input line by line, applies non-destructive transformations by default (use `-i` only after previewing), and outputs to `stdout`.

| Command | Description |
| :--- | :--- |
| `sed 's/a/A/' contacts.txt` | Replace only the **first** occurrence of `a` per line |
| `sed 's/a/A/g' contacts.txt` | Replace **all** (`g` = global) occurrences of `a` on every line |
| `sed -E 's#@[[:alnum:].-]+\.[[:alnum:]]{2,}#@redacted.invalid#g' contacts.txt` | Use `#` as an alternate delimiter to avoid escaping slashes or dots in domain redaction |
| `sed '/\|inactive\|/s/\|inactive\|/\|disabled\|/' contacts.txt` | Address filter: apply substitution **only** on lines matching `/\|inactive\|/` |
| `sed -E -e '2,$ s/,warn,/,warning,/' -e '2,$ s/([0-9]+)$/\1ms/' services.csv` | Chain multiple expressions (`-e`) starting from line 2 to end (`2,$`, skipping header) and reuse capture groups (`\1`) |
| `diff -u services.csv services-clean.csv \|\| true` | Preview unified diff (`-u`) between original and transformed files without failing scripts when differences exist (`\|\| true`) |

---

## 4. Field-Aware Filtering & Aggregation (`awk`)

`awk` automatically splits each line into numbered fields (`$1`, `$2`, `$3`, ...; `$0` is the whole line) and tracks line numbers in `NR`.

| Command | Description |
| :--- | :--- |
| `awk -F, 'NR > 1 {print $1, $2}' services.csv` | Set comma delimiter (`-F,`), skip header row (`NR > 1`), and print columns 1 and 2 |
| `awk -F, 'NR > 1 && $3 > 200 {print $1, $3}' services.csv` | Filter data rows where numeric column 3 exceeds `200` |
| `awk -F, 'NR > 1 {sum += $3; count++} END {printf "average_latency=%.1f\n", sum/count}' services.csv` | Accumulate sum and row count across records, then compute and format the average in the `END` block |

---

## 5. End-to-End Log & CSV Audit Pattern

    # 1. Extract valid emails and count matches
    grep -Eo '[[:alnum:]._-]+@[[:alnum:].-]+\.[[:alnum:]]{2,}' contacts.txt | tee emails.txt | wc -l

    # 2. Clean CSV values while preserving header row (lines 2 to $)
    sed -E -e '2,$ s/,warn,/,warning,/' -e '2,$ s/([0-9]+)$/\1ms/' services.csv > services-clean.csv

    # 3. Aggregate numeric SLA metrics with awk
    awk -F, 'NR > 1 {sum += $3; count++} END {printf "average_latency=%.1f\n", sum/count}' services.csv
