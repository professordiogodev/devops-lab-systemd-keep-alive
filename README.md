<p align="center"><img src="assets/banner.svg" alt="systemd: Keep Clippy Alive" width="100%"></p>

| | |
|-|-|
| **Time** | 90 min |
| **Cost** | free |
| **You need** | Your Ubuntu environment (WSL with systemd, or an OrbStack machine) with sudo |

## How this lab works

1. **Fork** this repository to your own GitHub account (button at the top right).
2. Clone **your fork** in your Ubuntu environment (WSL on Windows, your OrbStack machine on Mac).
3. Read the lab below (the same text is in [`LAB.md`](LAB.md)) and follow the mission.
4. Commit the files the lab asks for. There is no questionnaire: your files and your fork are the submission.
5. Commit and push. Open the **Actions** tab of your fork (click *I understand my workflows, go ahead and enable them* the first time). The **Lab check** shows what is still missing.
6. When the check is green, **submit the URL of your fork** in the course platform.

> [!NOTE]
> The check only looks at the files the lab asks you to commit. Your instructor reads your work and may ask you to explain any line.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## 🎬 The situation

<p align="center"><img src="assets/gifs/situation.gif?v=6c56fda1" width="300" alt="The service is killed, systemd waits two seconds and starts it again with a new PID"></p>

```text
POSTMORTEM - "Three hours of dead short links"            status: draft, action items open
Trigger    : a kernel update, staging server restarted Friday 18:02
Impact     : short links returned errors for three hours
Detected   : by a customer who tweeted about it
Root cause : Clippy was running only because one engineer had typed
             `nohup uvicorn ... &` in an SSH session weeks ago
Why         : 1. nothing started Clippy after the reboot
              2. nothing would have restarted it after a crash either
              3. its logs were in /tmp, a place nobody looks

Action items (owner: you)
  AI-1  The server starts Clippy at boot, as an unprivileged user
  AI-2  The server restarts Clippy after a crash, by itself
  AI-3  Logs live where the server keeps logs
  AI-4  A bug in Clippy must not become a bug in the whole server (optional)
```

On Monday your lead adds one sentence to the report: *"A server should keep our app alive by itself. Not a person, not a terminal. Make it so, and then try your best to kill it."*

> [!IMPORTANT]
> **Your mission**
> - See why the current way of running Clippy is fragile
> - Turn Clippy into a **systemd service** that starts at boot and restarts itself after a crash
> - Break it in three different ways and read what systemd tells you each time
> - Lock the service down so a bug in Clippy cannot become a bug in the whole server

**Words in this story:** a *postmortem* is the report a team writes after an incident, with what happened, why, and what to change (the *action items*, AI-1 to AI-4 above; each Part of this lab answers one). A *kernel update* is an update of the core of the operating system, and it needs a restart. `nohup ... &` starts a program in the background so it keeps running after you log out. An *unprivileged user* is any user that is not root.

**Time:** 90 min | **Cost:** free | **You need:** your Ubuntu environment with `sudo` (WSL with systemd, or your OrbStack machine)

> [!NOTE]
> **New to all of this?** Every step below says what to type, what you should see and what it means. Type the commands yourself and read each output before you go on.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Before you start: four words and two terminals

| Word | What it means here |
|------|--------------------|
| **process** | a program that is running right now. Each one has a number, its **PID** |
| **parent** | the process that started it (its **PPID**). If the parent is an SSH session that ends, the child is on its own |
| **service** | a program that should run all the time, in the background, also after a reboot |
| **systemd** | the program Ubuntu starts first. It starts, watches and restarts services. You talk to it with `systemctl` (control) and `journalctl` (logs) |

A service is described by a small text file called a **unit file**. Here is a complete one for a different, tiny program (it serves the files of a folder on port 9000), so you can see the shape before you write your own:

```ini
[Unit]
Description=A tiny file server
After=network.target

[Service]
User=www-data
WorkingDirectory=/srv/files
ExecStart=/usr/bin/python3 -m http.server 9000
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

Three sections: `[Unit]` says what it is and when to start it, `[Service]` says how to run it, `[Install]` says "start it at boot".

**Two terminals.** In Part 3 you watch logs in one terminal while you act in the other. Open a second tab now: Windows Terminal `Ctrl+Shift+T` (then open Ubuntu in it), Mac Terminal `Cmd+T` (then `ssh` or `orb` into your machine, as you did for the first one). In both, `cd` into the lab folder.

> [!TIP]
> A command that keeps running (like `journalctl -f`) does not give you the prompt back. Press `Ctrl+C` to stop it.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 0 - Set the scene

**Step 1.** Fork this repository, clone your fork inside your Ubuntu environment, go into its folder and look:

```bash
cd devops-lab-systemd-keep-alive
ls
```

You should see `LAB.md`, `setup.sh`, `chaos.sh`, `verify.sh` and `clippy.service` (the unit file you will fill in).

**Step 2.** Build the "Friday" server:

```bash
sudo ./setup.sh
```

It installs a few packages and Clippy in `/opt/clippy` (one or two minutes), then starts Clippy the fragile way. The last lines should be:

```text
{"status":"ok","version":"manual-start","uptime_seconds":0.34}

Clippy is up on port 8000. It is not managed by anything. Open LAB.md and start Part 1.
```

> `setup.sh` needs a systemd-enabled environment. On WSL, if it complains, follow the hint it prints (a two-line change in `/etc/wsl.conf`, then `wsl --shutdown` in PowerShell).

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 1 - Recon: how is it running today?

<p align="center"><img src="assets/gifs/recon.gif?v=ae8d211d" width="640" alt="Terminal recording: Clippy running as a loose process, no systemd unit, and the app gone after the simulated reboot"></p>

**Step 1. Find the process.**

```bash
ps -o pid,ppid,user,cmd -C uvicorn
```

You should see one line like this (your numbers differ):

```text
    PID    PPID USER     CMD
   4480    4476 clippy   /opt/clippy/venv/bin/python3 /opt/clippy/venv/bin/uvicorn api.main:app --host 0.0.0.0 --port 8000
```

Write down the PID, the parent PID, the user, and the end of the command (`api.main:app --host 0.0.0.0 --port 8000`): you will reuse it in Part 2.

**Step 2. Ask systemd about it.**

```bash
systemctl status clippy
```

It answers `Unit clippy.service could not be found.` What does that tell you about who is looking after Clippy?

**Step 3. Find the logs.**

```bash
cat /tmp/clippy-manual.log
```

They are in a file in `/tmp`. Would they survive a reboot? (Look up what Ubuntu does with `/tmp` at boot.)

> [!NOTE]
> **Predict**
> You are about to simulate the Friday reboot with `sudo ./chaos.sh reboot`. After it, what will `curl localhost:8000/healthz` return? Write your prediction down, run it, and compare.

```bash
sudo ./chaos.sh reboot
curl localhost:8000/healthz
```

You should see `Clippy process killed. Nothing will bring it back.` and then `curl: (7) Failed to connect to localhost port 8000`. That is the three-hour outage, in two seconds.

> [!NOTE]
> **Think** Nothing "crashed" here and nobody made a mistake. What was missing?

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 2 (AI-1, AI-2) - Build: make the server responsible

You will fill in the unit file `clippy.service` that is already in this repository. The goal is a file you could explain line by line to a colleague.

### 2.1 The requirements

Open `clippy.service` in your editor. Each `# TODO` line matches one row of this table. Replace each TODO with one real line, like the tiny file server example in "Before you start":

| Need | Setting to write |
|------|------------------|
| Starts at boot, after the network is up | `After=network.target` in `[Unit]`, `WantedBy=multi-user.target` in `[Install]` |
| Runs as the `clippy` user, never root | `User=` |
| Runs from `/opt/clippy` | `WorkingDirectory=` |
| Reports its version as `systemd-v1` in `/healthz` | the app reads `APP_VERSION`; you put it in a file (step 2.2) and load it with `EnvironmentFile=/etc/clippy/clippy.env` |
| Starts Clippy with the venv's uvicorn on port 8000 | `ExecStart=` followed by the **full path** `/opt/clippy/venv/bin/uvicorn` and the arguments you noted in Part 1 |
| Comes back after a crash, but waits 2 seconds first | `Restart=on-failure` and `RestartSec=` |

Read `man systemd.service` (press `/` to search, `q` to quit) or search the web for "systemd.service Restart" if you want the details of an option.

> [!IMPORTANT]
> In a unit file a comment must be on its own line. `User=clippy # the app user` does **not** work: systemd reads the whole rest of the line as the value.

### 2.2 The environment file

`APP_VERSION` lives in its own small file, so you can change the version without touching the unit. Create the folder and the file (the `tee` command writes what it receives into a file, and `sudo` lets it write in `/etc`):

```bash
sudo mkdir -p /etc/clippy
echo 'APP_VERSION=systemd-v1' | sudo tee /etc/clippy/clippy.env
```

`tee` also prints the line back: `APP_VERSION=systemd-v1`.

### 2.3 Install it and start it

Copy your unit to the place where systemd looks for unit files, tell systemd to re-read its files, then **enable** (start at boot) and start it now:

```bash
sudo cp clippy.service /etc/systemd/system/clippy.service
sudo systemctl daemon-reload
sudo systemctl enable --now clippy
```

The last command prints `Created symlink ...`: that link is what "enabled" means.

> [!NOTE]
> **Predict** Port 8000 is still used by the old manual process, if it is somehow still alive. What do you expect? (If you ran `chaos.sh reboot` it is dead, so the new service starts cleanly.)

**Check it:**

```bash
systemctl status clippy
curl localhost:8000/healthz
```

You should see (trimmed):

```text
● clippy.service - Clippy URL shortener
     Loaded: loaded (/etc/systemd/system/clippy.service; enabled; preset: enabled)
     Active: active (running) since Mon 2026-11-30 08:11:47 WET; 3s ago
   Main PID: 4729 (uvicorn)
```

and `{"status":"ok","version":"systemd-v1",...}`. If you see `failed` or `activating (auto-restart)` instead, go to **Stuck?** at the end of this part.

> **The apply loop.** From now on, every time you change `clippy.service`, run these three lines. Keep them handy:
>
> ```bash
> sudo cp clippy.service /etc/systemd/system/clippy.service
> sudo systemctl daemon-reload
> sudo systemctl restart clippy
> ```

> [!TIP]
> **Checkpoint**
> - `systemctl status clippy` shows `active (running)` and `enabled`
> - `curl localhost:8000/healthz` now reports `"version":"systemd-v1"`
> - Commit your `clippy.service` (it is already in the repository folder)

> [!TIP]
> **Stuck?**
>
> | You see | It means | Do this |
> |---------|----------|---------|
> | `status=203/EXEC` | systemd could not run the program in `ExecStart=` | the path must be complete and exact: `/opt/clippy/venv/bin/uvicorn` |
> | `status=200/CHDIR` | the `WorkingDirectory=` does not exist | check the spelling: `/opt/clippy` |
> | `status=217/USER` | the user in `User=` does not exist | it must be `clippy` |
> | `Failed to load environment files` | the file in `EnvironmentFile=` is missing | redo step 2.2 |
> | `Address already in use` in the log | the old manual Clippy still runs | `sudo ./chaos.sh reboot`, then `sudo systemctl restart clippy` |
> | anything else | | `journalctl -u clippy -n 30` shows the last 30 log lines: read the first error |

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 3 (AI-3) - Watch it live

In the **second** terminal, follow the logs (`-u clippy` means "only this unit", `-f` means "follow: keep printing new lines"):

```bash
journalctl -u clippy -f
```

In the **first** terminal send some traffic:

```bash
curl -s -X POST localhost:8000/shorten -H 'content-type: application/json' -d '{"url":"https://ironhack.com"}'
curl -s localhost:8000/stats
```

Watch the lines appear in the second terminal. These logs now live in the **journal**, not in a file somebody has to remember. Leave the second terminal running for Part 4.

> [!NOTE]
> **Think** What did you gain compared with `/tmp/clippy-manual.log`? Try `journalctl -u clippy --since "5 minutes ago"` and `journalctl -u clippy -p err` in the first terminal.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 4 - Break it (three ways)

### 4.1 The crash

> [!NOTE]
> **Predict** You will kill Clippy with `sudo ./chaos.sh kill` (a `kill -9`, the hardest way to stop a process). How long until it is back, and will the PID change?

```bash
systemctl show clippy -p MainPID,NRestarts    # note both numbers
sudo ./chaos.sh kill
sleep 4
systemctl show clippy -p MainPID,NRestarts    # compare
```

You should see a new `MainPID` and `NRestarts=1`. In the log terminal you should see these lines:

```text
clippy.service: Main process exited, code=killed, status=9/KILL
clippy.service: Failed with result 'signal'.
clippy.service: Scheduled restart job, restart counter is at 1.
Started clippy.service - Clippy URL shortener.
```

### 4.2 The polite stop

> [!NOTE]
> **Predict** Now send a polite `SIGTERM` (the "please stop" signal): `sudo kill -TERM $(systemctl show clippy -p MainPID --value)`. Will `Restart=on-failure` bring Clippy back?

```bash
sudo kill -TERM $(systemctl show clippy -p MainPID --value)
sleep 4
systemctl is-active clippy
```

The part in `$( ... )` runs first and is replaced by its output, the PID. Was the prediction right? Look at the log: how did uvicorn exit? Then change the unit to `Restart=always`, run the apply loop, and repeat the `kill -TERM`. What changed?

> [!NOTE]
> **Think** When is it good that a service does not come back after a stop? When would you absolutely want `Restart=always`?

Set the unit back to what you prefer for Clippy, run the apply loop, and make sure it is running (`systemctl is-active clippy` says `active`).

### 4.3 The typo

A teammate "tidies" the unit file. In your `clippy.service`, change `uvicorn` to `uvicorm` in the `ExecStart=` line, then run the apply loop and look:

```bash
systemctl status clippy
```

Read the status output carefully. You should see something like:

```text
     Active: activating (auto-restart) (Result: exit-code) since Mon 2026-11-30 08:11:58 WET; 1s ago
    Process: 4876 ExecStart=/opt/clippy/venv/bin/uvicorm api.main:app --host 0.0.0.0 --port 8000 (code=exited, status=203/EXEC)
```

Find the **exact code** (`status=203/EXEC`) and look it up: `man systemd.exec`, then type `/PROCESS EXIT CODES` and press Enter. Use capitals: the man page prints its section titles in capitals, and the search is case-sensitive. Then type `/203` and Enter to jump to your code (`n` goes to the next match).

> [!WARNING]
> **Break it**
> Fix the typo, then add a second, different mistake of your choice (wrong `WorkingDirectory`, wrong `User`, a missing `EnvironmentFile`). For each one note: which command revealed it, and which words in the output pointed at the cause. This is the debugging loop you will use for the rest of your career: **status, then journal, then man page**.

Restore a working unit (apply loop, then `curl localhost:8000/healthz`) before moving on.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 5 (AI-4, optional) - Lock it down

> [!TIP]
> This part is optional. If your time is up, skip to Verify: `verify.sh` shows the hardening lines as `INFO`, and they never make it fail.

Clippy is internet-facing. If someone finds a bug in it, what could they do on this server? systemd can answer that:

```bash
systemd-analyze security clippy
```

It prints a long list (scroll up to read it) and ends with an exposure score from 0 (perfectly locked down) to 10 (wide open). A basic unit gets about this (remember the number, to compare it after hardening):

```text
→ Overall exposure level for clippy.service: 9.2 UNSAFE
```

Now harden the `[Service]` section. Add these settings **one or two at a time**, run the apply loop, and check that `curl localhost:8000/healthz` still answers before you add more:

| Setting | What it takes away |
|---------|--------------------|
| `NoNewPrivileges=yes` | the app can never gain more rights than it starts with |
| `PrivateTmp=yes` | the app gets its own empty `/tmp`, invisible to others |
| `ProtectSystem=strict` | the whole filesystem is read-only for the app |
| `ProtectHome=yes` | the app cannot see anyone's home folder |
| `PrivateDevices=yes` | no access to disks and other hardware devices |
| `RestrictAddressFamilies=AF_INET AF_INET6 AF_UNIX` | it can only use normal network and local sockets |

Run `systemd-analyze security clippy` again. These six bring the score to about **8.8**: better, not enough. Your goal is a score **below 6.0**. Look at the rows still marked with a red cross (each row names the setting) and add more. These are safe for Clippy, and five or six of them are enough:

| Setting | What it takes away |
|---------|--------------------|
| `ProtectKernelTunables=yes` | changing kernel settings under `/proc/sys` |
| `ProtectKernelModules=yes` | loading kernel modules |
| `ProtectControlGroups=yes` | changing the resource groups systemd uses |
| `RestrictSUIDSGID=yes` | creating setuid files (you met them in the permissions lab) |
| `RestrictNamespaces=yes` | creating containers-inside-the-app |
| `LockPersonality=yes` | switching to old, odd execution modes |
| `RestrictRealtime=yes` | grabbing real-time CPU priority |
| `CapabilityBoundingSet=` | every root superpower, at once (an empty value means "none") |
| `SystemCallArchitectures=native` | system calls of other CPU types |

With the first six plus all nine, the score in our test was **5.1**. Keep the new last line next to the old one: it is your "after".

> [!TIP]
> **Stuck?** If a setting makes the service fail to start, `systemctl status clippy` tells you. Remove the last one you added, run the apply loop, and try another. Clippy keeps everything in memory, so it needs almost nothing from the filesystem.

> [!NOTE]
> **Note for OrbStack users:** OrbStack machines run in a container and neutralise some sandboxing settings at runtime, so `systemctl show` may print `NoNewPrivileges=no` even though your unit says `yes`. On a real server or in WSL they bite. Keep them in your unit anyway; the optional hardening lines of `verify.sh` read your unit file.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Verify

<p align="center"><img src="assets/gifs/verify.gif?v=386da37e" width="640" alt="Terminal recording: verify.sh ending with ALL CHECKS PASSED"></p>

```bash
sudo ./verify.sh
```

It runs 11 checks, grouped by topic, plus three `INFO` lines about the optional hardening of Part 5 (they never count as a failure). Each line starts with `PASS` or `FAIL` and says what must be true; a `FAIL` line tells you which setting or behaviour to look at. `verify.sh` kills your service on purpose to prove it comes back, so do not be alarmed. You need the last line to say **ALL CHECKS PASSED (11/11)**.

<!-- teardown:start (generated by labs.py, do not edit) -->
## Tear down (mandatory)

<p align="center"><img src="assets/gifs/teardown.gif?v=69af292c" width="640" alt="Terminal recording: teardown.sh then verify-teardown.sh ending with TEARDOWN VERIFIED 7 of 7"></p>

Leftovers keep doors open and pollute the next lab. Removing what you created is part of the job: **prove it is gone**.

Do this **last**, after `verify.sh` is green and your files are pushed (once you tear down, the lab can no longer be verified).

1. Run `sudo ./teardown.sh`. It stops and removes the service, the `clippy` user, `/opt/clippy` and `/etc/clippy`.

Then run the proof:

```bash
sudo ./verify-teardown.sh
```

It prints a list of checks and must end with **TEARDOWN VERIFIED**. If it reports leftovers, remove them and run it again.
<!-- teardown:end -->

<!-- submission:start (generated by labs.py, do not edit) -->
## 📬 Submission

Commit and push these files to **your fork**, then submit the **URL of your fork**:

- `clippy.service`: your unit file, committed to the repo

Open the **Actions** tab of your fork to see the Lab check. Your instructor reads your files and may ask you to explain any line.
<!-- submission:end -->
