![THE_FACTORY logo](TheFactory.png)

**A Linux terminal workshop for preparing, repairing, trimming, and organizing video collections.**

# THE_FACTORY — Terminal Recovery

**Emergency recovery: apparent freeze after encoding**

If Factory finishes a long encode but stops responding at the next prompt, do not immediately close the window or kill the process. A completed ARCHIE batch in V245.14 left its terminal in noncanonical, non-echoing mode. The following procedure restored operator control without restarting Factory or losing the completed work.

Open a **second terminal** to run these commands. Leave the affected Factory window open.

## 1. Check for active processing

```bash
ps -eo pid,ppid,pgid,tpgid,stat,tty,wchan:24,args | grep -Ei 'factory|ffmpeg|ffprobe|smartcut|smc\.app|tar '
```

Look for Factory and its processing workers. Ignore the line belonging to `grep` itself. If FFmpeg or another worker is still active, the operation may not have finished; do not assume that it is frozen. The process list is a diagnostic, not proof that all work has completed.

## 2. Identify the affected terminal and Factory process

```bash
ps -u "$USER" -o pid,ppid,pgid,tpgid,stat,tty,wchan:24,args --sort=tty | awk 'NR==1 || $6!="?"'
```

Look for a command such as `/bin/bash ./factory.sh`. Note its `PID` and the terminal in the `TT` column (for example, `pts/8`). `S+` indicates a sleeping foreground process; `wait_woken` can be consistent with waiting for input but is not conclusive by itself.

If multiple Factory windows are open, use the following command to identify their working directories and terminal settings. Replace the example PID numbers with the Factory PIDs from your own process list; include only one PID if appropriate.

```bash
for pid in 2813933 2890702; do
    echo "===== PID $pid ====="
    echo "Working directory:"
    readlink "/proc/$pid/cwd"
    echo "Standard input:"
    readlink "/proc/$pid/fd/0"
    echo "Terminal settings:"
    ttydev=$(ps -p "$pid" -o tty= | xargs)
    if [[ "$ttydev" == pts/* ]]; then
        stty -F "/dev/$ttydev" -a
    fi
    echo
done
```

The working directory identifies the Factory instance. Standard input should identify its terminal, such as `/dev/pts/8`. At an ordinary interactive prompt, look for `icanon`, `echo`, and `icrnl`. In the confirmed failure these appeared as `-icanon`, `-echo`, and `-icrnl`, indicating that normal line input, keyboard echo, and Enter-key translation were disabled. Compare with a healthy Factory window if one is available.

## 3. Restore the affected terminal

If Factory is at a normal prompt and the terminal settings are abnormal, run this from the second terminal:

```bash
stty -F /dev/pts/8 sane
```

**Replace `8` with the number after `pts/` in the affected Factory process's `TT` column.** For example, if the process is on `pts/3`, use `/dev/pts/3`. Confirm the working directory and standard input first so that you do not reset the wrong terminal.

Return to the affected Factory window. Press Enter once if needed to finish the pending input, then read the current prompt and proceed normally. In the confirmed case, Factory resumed from its tarball step. The `sane` command restores conventional terminal settings, not necessarily every customized setting. If recovery fails, retain the diagnostic output before considering termination.

**Development record (December 6, 2026):** four ARCHIE outputs completed successfully; the process remained alive but terminal input settings were abnormal. Manual restoration succeeded. The code path responsible for leaving these settings altered is not yet proven. Terminal input isolation and exact terminal-state restoration are required development corrections for background processing; this recovery procedure remains useful independently of those repairs.

---

[Return to the main Factory README](README.md)
