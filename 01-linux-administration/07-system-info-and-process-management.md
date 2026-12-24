# System Information & Process Management (`uname`, `ps`, `top`, `kill`, `nohup`, `dmesg`)

Reference guide covering Linux host and kernel inspection, load averages, process monitoring (`ps`, `top`), signals (`SIGTERM` vs. `SIGKILL`), job control (`jobs`, `bg`, `fg`), detached background execution (`nohup`), exit statuses (`$?`), and kernel ring buffer diagnostics (`dmesg`).

---

## 1. System Identification, Uptime & Load Averages

| Command | Description |
| :--- | :--- |
| `uname -srm` | Print kernel name (`-s`), release (`-r`), and machine hardware architecture (`-m`) |
| `uname -a` | Display full system kernel string (hostname, kernel build, timestamp, architecture) |
| `cat /etc/os-release` | Read distribution metadata (`PRETTY_NAME`, `VERSION_ID`, `ID_LIKE`, codename) |
| `uptime` | Show running time, logged-in users, and **1 / 5 / 15-minute load averages** |
| `cat /proc/loadavg` | Raw load average metrics plus `runnable/total` kernel scheduling entities and last PID |

---

## 2. Inspecting Processes (`ps`, `top`, `pgrep`)

| Command | Description |
| :--- | :--- |
| `ps -eo pid,ppid,user,stat,comm --sort=pid` | Custom snapshot showing PID, parent PID (`PPID`), owner, state (`STAT`), and command sorted by PID |
| `ps aux` | BSD-style full process list with CPU%, MEM%, virtual (`VSZ`) and resident (`RSS`) memory |
| `ps -o pid,ppid,user,stat,etime,args -p "$pid"` | Inspect elapsed runtime (`etime`) and full arguments for one specific PID |
| `top -b -n 1 \| head -n 12` | Run `top` in **batch mode** (`-b`) for a single non-interactive snapshot (`-n 1`) |
| `pgrep -af labex-worker` | Search running processes by name/full command line (`-f`) and print PID + arguments (`-a`) |

---

## 3. Process Signals & Termination (`kill` & `pkill`)

Always try graceful termination (**`SIGTERM` / 15**) first so applications can flush buffers, close sockets, and remove lock files. Use **`SIGKILL` / 9** only when a process ignores `SIGTERM`.

| Command | Signal | Behavior |
| :--- | :--- | :--- |
| `kill "$pid"` / `kill -TERM "$pid"` | `SIGTERM` (`15`) | Graceful shutdown request (can be caught or ignored by the process) |
| `kill -KILL "$pid"` / `kill -9 "$pid"` | `SIGKILL` (`9`) | Immediate kernel-level termination (cannot be caught, blocked, or ignored) |
| `pkill -TERM -f '^labex-helper 300$'` | `SIGTERM` (`15`) | Terminate processes matching an exact full-command regex pattern (`-f`) |
| `wait "$pid" 2>/dev/null \|\| true` | — | Reap finished background child job without failing scripts on non-zero exit |

---

## 4. Shell Job Control & Detached Execution (`jobs`, `bg`, `fg`, `nohup`)

| Command / Shortcut | Description |
| :--- | :--- |
| `command &` | Start a command immediately in the **background** (`$!` captures its PID) |
| `Ctrl + Z` | Suspend (`SIGTSTP`) the current foreground job |
| `jobs -l` | List active/suspended background jobs in the current shell with their PIDs (`-l`) |
| `bg %1` | Resume suspended job `%1` in the background |
| `fg %1` | Bring job `%1` back to the foreground (`Ctrl + C` sends `SIGINT`) |
| `nohup cmd < /dev/null > out.log 2>&1 &` | Run a command immune to terminal hangup (`SIGHUP`) with explicit log redirection |

---

## 5. Exit Statuses & Kernel Diagnostics (`$?` & `dmesg`)

| Command | Description |
| :--- | :--- |
| `echo $?` | Inspect the numeric exit status of the previous command (`0` = success; `1-255` = error, e.g., `2` for missing path in `ls`) |
| `sudo dmesg \| tail -n 10` | View the most recent kernel ring buffer messages |
| `sudo dmesg --level=err,warn \| tail -n 10` | Filter kernel messages exclusively for errors and warnings |
| `sudo dmesg \| grep -Ei 'disk\|filesystem\|network\|eth'` | Search boot/kernel logs for storage, filesystem mount, or network interface events |

---

## 6. Safe Process Inspection & Cleanup Pattern

    # 1. Start a named worker and record its PID
    bash -c 'exec -a labex-worker sleep 300' &
    worker_pid=$!
    echo "$worker_pid" > worker.pid

    # 2. Try graceful SIGTERM before escalating to SIGKILL
    kill -TERM "$(cat worker.pid)"
    sleep 1
    ps -p "$(cat worker.pid)" || echo "Stopped cleanly after SIGTERM"
