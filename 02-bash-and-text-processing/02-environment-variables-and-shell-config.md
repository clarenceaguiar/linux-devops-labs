# Environment Variables, PATH & Shell Configuration

Reference guide covering local vs. exported environment variables, standard Linux system variables, `PATH` customization, persistence via `~/.bashrc`, and multi-line file generation using Here Documents (`EOF`).

---

## 1. Shell Variables vs. Environment Variables

* **Local (Shell) Variable:** Exists only inside the current shell session and is **not** inherited by child processes (`VAR="value"`).
* **Environment Variable:** Exported to the environment and automatically inherited by any child processes or scripts launched from that shell (`export VAR="value"`).

| Command | Description |
| :--- | :--- |
| `APP_ENV="production"` | Define a local shell variable (no spaces around `=`) |
| `export APP_ENV="production"` | Export a variable so child processes can read it |
| `echo "$APP_ENV"` | Print variable value with standard newline output |
| `printf "Env: %s,n" "$APP_ENV"` | Print formatted variable output (safer and more portable than `echo`) |
| `printenv` / `printenv PATH` | List all exported environment variables or inspect a specific one |
| `unset APP_ENV` | Remove a variable or function from the current shell environment |

---

## 2. Core System Environment Variables

| Variable | Purpose |
| :--- | :--- |
| **`HOME`** | Path to the current user's personal home directory (e.g., `/home/clarence`) |
| **`USER`** | Username of the currently logged-in account |
| **`SHELL`** | Path to the user's configured default login shell (e.g., `/bin/bash`) |
| **`PWD`** | Tracks the current working directory (*Print Working Directory*) |
| **`PATH`** | Colon-separated (`:`) list of directories searched in order when executing commands |
| **`TERM`** | Defines terminal capabilities and color/key support for interactive CLI programs (e.g., `xterm-256color`) |

---

## 3. Customizing `PATH` & Persisting via `~/.bashrc`

Adding a custom binary or script directory (such as `~/bin` or `~/.local/bin`) to `PATH` in `~/.bashrc` allows executing tools from anywhere without typing their full path:

* `export PATH="$PATH:$HOME/bin"` — Append a user binary directory to the executable search path.
* `echo 'export PATH="$PATH:$HOME/bin"' >> ~/.bashrc` — Persist the change across new terminal sessions.
* `source ~/.bashrc` — Reload the configuration file immediately in the current shell.

---

## 4. Generating Scripts & Configs with Here Documents (`EOF`)

A **Here Document (`<< 'EOF'`)** writes multi-line blocks cleanly into a file. Quoting `'EOF'` prevents premature variable expansion while writing the file (preserving `$VAR` literals inside scripts):

* Payload pattern: `cat > script.sh << 'EOF'` followed by the shebang (`#!/usr/bin/env bash`), the script body, and `EOF` on its own line.
```
cat > script.sh << 'EOF'
#!/usr/bin/env bash
echo "Running as user: $USER"
echo "Current directory: $PWD"
EOF

chmod +x script.sh

```
