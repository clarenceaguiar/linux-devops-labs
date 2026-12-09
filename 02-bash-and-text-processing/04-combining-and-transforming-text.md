# Combining & Transforming Text Streams (`tr`, `paste`, `join`)

Reference guide covering character-level normalization (`tr`), positional column merging (`paste`), relational key joining across sorted datasets (`join`), and structured CSV report generation.

---

## 1. Character Translation, Squeezing & Deletion (`tr`)

`tr` reads exclusively from `stdin` (use `< file` or pipes `|`) to translate, collapse, or strip individual characters.

| Command | Description |
| :--- | :--- |
| `tr '[:upper:]' '[:lower:]' < raw-services.txt` | Convert all uppercase characters to lowercase using POSIX character classes |
| `tr -s ','` | Squeeze (`-s`) consecutive repeated delimiters (`,,,`) into a single comma (`,`) |
| `tr -d ' '` | Delete (`-d`) all space characters from the stream |
| `tr ' ' ',' < service-details.txt` | Convert space-delimited columns into comma-separated values (`.csv`) |

---

## 2. Positional Column Merging (`paste`)

`paste` merges lines from multiple files side-by-side by line number (row 1 with row 1, row 2 with row 2), without inspecting key values.

| Command | Description |
| :--- | :--- |
| `paste services.txt owners.txt` | Merge lines from two files side-by-side separated by a default `TAB` character |
| `paste -d, services.txt owners.txt` | Merge files side-by-side using a custom delimiter (`-d,`) to produce clean CSV columns |

---

## 3. Relational Key Joining (`join`)

`join` performs an SQL-style inner join on a shared key field (field 1 by default). **Prerequisite:** Both input files must be sorted on the join key beforehand (`sort -k1,1`).

| Command | Description |
| :--- | :--- |
| `sort -k1,1 ports-unsorted.txt > ports.txt` | Sort file alphabetically by the first field (`-k1,1`) to prepare for `join` |
| `join ports.txt states.txt` | Join two pre-sorted files on their matching first column (`service`) |

---

## 4. CSV Header Injection & Data Row Counting

Command grouping (`{ ...; }`) combines multiple outputs into a single redirected stream without spawning a subshell, while `tail -n +2` skips the header row during metrics calculation.

| Command | Description |
| :--- | :--- |
| `{ echo 'service,port,state'; cat service-report.csv; } > report.csv` | Prepend a CSV header line to existing rows in a single file write |
| `tail -n +2 report.csv \| wc -l \| tr -d ' '` | Start reading from line `2` (`+2`, skipping header), count data rows, and strip padding whitespace |

---

## 5. End-to-End Text Normalization & Reporting Workflow

    # 1. Normalize messy input string
    tr '[:upper:]' '[:lower:]' < raw-services.txt | tr -s ',' | tr -d ' ' > clean-services.txt

    # 2. Sort & relationally join two datasets into a headed CSV report
    sort -k1,1 ports-unsorted.txt > ports.txt
    sort -k1,1 states-unsorted.txt > states.txt
    join ports.txt states.txt | tr ' ' ',' > service-report.csv
    { echo 'service,port,state'; cat service-report.csv; } > service-report-with-header.csv
