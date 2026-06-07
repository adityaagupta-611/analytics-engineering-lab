# Step 0 — Dev Environment Setup

Complete reference for setting up a local data engineering development environment on Windows. Covers WSL2, Docker, Git, GitHub, and VS Code — including every pitfall encountered and how to resolve it.

- **OS:** Windows 11 + WSL2 (Ubuntu)
- **Status:** Verified working
- **Precedes:** Project 1 — Docker Compose Platform

---

## 1. Why this setup exists

Every tool in the modern data stack — Docker, dbt, Airflow CLI, AWS CLI, kubectl — is built for Linux. Running them natively on Windows causes constant compatibility issues, path differences, and permission errors.

The solution is **WSL2**: a real Linux kernel running inside Windows. You get a genuine Ubuntu terminal, and everything works exactly as the documentation says. Docker Desktop uses WSL2 as its engine on Windows anyway — so this isn't optional, it's the foundation.

### Key concepts

**WSL2** — Windows Subsystem for Linux 2. A real Linux kernel embedded in Windows. Not emulation — actual Linux.

**Ubuntu** — The Linux distribution installed inside WSL2. Comes with apt package manager, bash shell, and everything needed for development.

**Windows Terminal** — Microsoft's modern terminal app. Supports multiple tabs — Ubuntu, PowerShell, CMD — in one window. Set Ubuntu as the default profile.

**WSL Filesystem** — Files inside WSL2 live at `/home/username/` — NOT on C: drive. Always keep project files here. Docker performance is significantly better from the WSL2 filesystem.

---

## 2. Setup sequence

> **Order matters.** WSL2 + Ubuntu must exist before Docker and VS Code can connect to it. Complete Step 1 fully including the restart before anything else.

### Step 1 — WSL2 + Ubuntu

Open PowerShell as Administrator and run:

```bash
wsl --install
```

This enables WSL2 AND downloads Ubuntu in one step. Requires a restart.

After restart: Ubuntu opens automatically. Create a Linux username (lowercase, no spaces) and password. Write down the password — you need it for sudo commands.

Verify:
```bash
wsl --list --verbose
```
Expected: Ubuntu listed with STATE: Running and VERSION: 2

### Step 2 — Windows Terminal

Install from Microsoft Store or via PowerShell:

```bash
winget install Microsoft.WindowsTerminal
```

After install: Settings → Startup → Default profile → Ubuntu. Every new tab now opens in Linux.

### Step 3 — Docker Desktop

Download from docker.com/products/docker-desktop. Two critical settings after install:

- Settings → General → "Use the WSL 2 based engine" ✓
- Settings → Resources → WSL Integration → toggle on Ubuntu ✓
- Settings → General → "Start Docker Desktop when you log in" ✓
- Settings → Resources → Memory: 8GB minimum, CPUs: 4

### Step 4 — Git inside Ubuntu

Install Git inside Ubuntu — not Git for Windows. All project work runs in the Ubuntu terminal so Git belongs there too.

```bash
sudo apt update && sudo apt install git -y
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
```

### Step 5 — GitHub SSH key

Generate an SSH key pair inside Ubuntu. The public key goes to GitHub so you can push and pull without typing a password.

```bash
ssh-keygen -t ed25519 -C "your@email.com"
cat ~/.ssh/id_ed25519.pub
```

Copy the full output including the email at the end. Go to github.com → Settings → SSH and GPG keys → New SSH key → paste → save.

Verify:
```bash
ssh -T git@github.com
```
Expected: `Hi USERNAME! You've successfully authenticated`

### Step 6 — VS Code + WSL extension

Download from code.visualstudio.com. Install the WSL extension by Microsoft inside VS Code. Then from Ubuntu terminal:

```bash
code .
```

VS Code downloads a one-time Linux server component. After install, the bottom-left corner shows a green **WSL: Ubuntu** badge confirming it's connected to Linux.

To open VS Code in an existing window instead of spawning a new one:
```bash
code . -r
```

### Step 7 — GitHub CLI

```bash
curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg | sudo dd of=/usr/share/keyrings/githubcli-archive-keyring.gpg

echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null

sudo apt update && sudo apt install gh -y
```

Authenticate:
```bash
gh auth login
```
Select: GitHub.com → SSH → id_ed25519.pub → Login with web browser

### Step 8 — Claude Code

Install Node.js first:
```bash
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt install -y nodejs
```

Install Claude Code:
```bash
sudo npm install -g @anthropic-ai/claude-code
```

Authenticate:
```bash
claude
```
Follows a browser-based login flow with your Anthropic account.

---

## 3. Native Linux vs Windows + WSL2

| Aspect | Native Linux | Windows + WSL2 |
|--------|-------------|----------------|
| Docker engine | Runs natively, no VM layer | Runs inside WSL2 VM, negligible performance difference for dev |
| Filesystem | One filesystem, project at ~/project | Two filesystems — keep project inside WSL2 at /home/user/ |
| Terminal | Linux by default, no setup | Requires WSL2 setup and Windows Terminal configuration |
| CLI tools | Install and run identically to docs | Install and run identically inside Ubuntu |
| IDE connection | Already Linux, no config needed | VS Code needs WSL extension, one-time setup |

> **The one rule that matters on Windows:** Never put project files on C: drive and mount them into Docker. Always work from `/home/adigu/` inside WSL2. Docker volume mounts from the Windows filesystem are slow and cause file-watching issues.

---

## 4. Pitfalls encountered and resolved

### WSL install errors 0x80072efe / 0x80072eff
**What happened:** Running `wsl --install` failed mid-download with network interruption errors.

**Resolution:** Install Ubuntu directly through the Microsoft Store instead. Search "Ubuntu 22.04 LTS" and install from there. If a partial install exists, run `wsl --unregister Ubuntu` first then retry.

---

### Terminal opening in /mnt/c/WINDOWS/system32
**What happened:** Ubuntu terminal opened in the Windows filesystem instead of the Linux home directory.

**Resolution:** Immediate fix: `cd ~` from anywhere takes you home. Permanent fix: Windows Terminal → Settings → Ubuntu profile → Starting directory → set to `//wsl$/Ubuntu/home/adigu`.

---

### ~ showing as /home/adigu
**What happened:** Running `cat ~/.ssh/id_ed25519.pub` expanded `~` to show the full path `/home/adigu/.ssh`, causing confusion about whether the file was in the right location.

**Resolution:** `~` and `/home/adigu` are identical. Tilde is just a shortcut symbol. Nothing is wrong when you see the full path expanded.

---

### SSH key generated in PowerShell instead of Ubuntu
**What happened:** ssh-keygen was run in PowerShell instead of Ubuntu. Keys generated in Windows live in a different location and are not accessible to Git operations inside WSL2.

**Resolution:** Always verify your environment first: `echo $SHELL` should return `/bin/bash`. If not, switch to Ubuntu and regenerate the key there.

---

### 'code' command not found after VS Code install
**What happened:** After installing VS Code on Windows, running `code .` in Ubuntu returned "command not found". The currently running terminal had loaded PATH before VS Code's install added the code command to it.

**Resolution:** Close the terminal tab and open a fresh Ubuntu tab. Always open a fresh terminal after installing software that adds CLI commands.

---

### Confusion between PowerShell and Ubuntu terminal
**What happened:** When WSL2 is active, PowerShell can run Linux commands making it hard to tell which environment you're in.

**Resolution:** One definitive command: `echo $SHELL`. Returns `/bin/bash` in Ubuntu, returns nothing in PowerShell. PowerShell prompts start with `PS C:\`. Ubuntu prompts show `username@machine:~$`.

---

### IDE choice — no paid JetBrains license available
**What happened:** Initially planned IntelliJ IDEA or PyCharm. IntelliJ IDEA Community has weak Python support. PyCharm Community has no SQL or Dockerfile support. DataGrip has no free tier.

**Resolution:** VS Code is the correct free choice. Handles Python, YAML, SQL, Dockerfiles, Markdown, and properties files natively. The WSL extension provides first-class Linux integration.

---

### sudo password input appears invisible
**What happened:** Typing a password after sudo showed nothing on screen — no dots, no asterisks.

**Resolution:** This is intentional Linux security behaviour, not a bug. The terminal deliberately shows nothing when you type a password. Just type it and press Enter.

---

## 5. Final verification

Run all five from your Ubuntu terminal with Docker Desktop open:

```bash
# Confirm Linux environment
uname -a

# Confirm Docker
docker --version

# Confirm Docker Compose
docker compose version

# Confirm Git
git --version

# Confirm GitHub SSH
ssh -T git@github.com
```

All five should return without errors. VS Code should show green **WSL: Ubuntu** badge in the bottom-left corner.

---

## 6. Daily workflow quick reference

**Starting a session:**
```bash
cd ~/analytics-engineering-lab
code . -r
```
Docker Desktop auto-starts. VS Code opens with WSL: Ubuntu badge. Open terminal inside VS Code with Ctrl+`.

**If something seems wrong:**
```bash
echo $SHELL          # am I in Ubuntu? → /bin/bash
pwd                  # am I in the right folder? → /home/adigu/...
docker ps            # is Docker running? → table of containers
```

---

*Step 0 complete — proceed to Project 1: Docker Compose Platform*