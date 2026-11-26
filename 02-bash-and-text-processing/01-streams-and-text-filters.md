# I/O Redirection, File Search & Text Processing

## 1. File Creation, Search & Comparison
| Command | Description |
| :--- | :--- |
| `touch file{1..10}.log` | Use Bash brace expansion to generate 10 sequential files (`file1.log` to `file10.log`) |
| `find / -name "*.conf" > found.txt 2> denied.txt` | Search for `.conf` files, routing `stdout` (`>`) and `stderr` (`2>`) to separate files |
| `diff file1.txt file2.txt` | Line-by-line comparison between two files (use `-r` for directories; order matters) |
| `cmp file1 file2` | Byte-by-byte comparison; returns no output if files are identical |

---

## 2. Pipes & Stream Redirection
| Command | Description |
| :--- | :--- |
| `echo "Important data" \| tee /saved.txt` | Print output to terminal (`stdout`) AND write it to a file simultaneously |

---

## 3. Text Filtering & Transformation (`sed` & `awk`)
| Command | Description |
| :--- | :--- |
| `sed 's/old/new/g' file` | Stream editor: globally (`g`) replace every occurrence of `old` with `new` |
| `awk -F: '{print $1}' /etc/passwd` | Set `:` as field delimiter (`-F:`) and extract the 1st column (usernames) |
| `awk '$3 > 100' data.txt` | Filter and print rows where the 3rd column numeric value is greater than `100` |
