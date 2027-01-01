# AI-Assisted Automated Setup Manual: x86_64 Ubuntu Server on Apple Silicon Mac (UTM)

> **Audience:** Local terminal-capable AI coding agents (e.g., Codex CLI, Claude Code, Gemini CLI, or equivalent local agents with shell access) running on a student's Apple Silicon Mac.  
> **Student Communication Language:** **Hungarian (`hu`) by default**, unless the student explicitly asks for another language. Keep explanations clear, beginner-friendly, and concise so the student understands what is being installed without needing to know UTM, QEMU, Subiquity, SSH, or 9p internals.  
> **Course Context:** *Számítási rendszerek architektúrája* (Computer Systems Architecture), Babeș–Bolyai University — emulated `x86_64` (`amd64`) Ubuntu Server environment on Apple Silicon (`arm64`) macOS using UTM's QEMU backend.

---

## 1. Mission, Rules, and Policy

### 1.1. Goal

Provision, configure, and end-to-end verify a working, reboot-persistent `x86_64` Ubuntu Server 24.04 LTS virtual machine in UTM on an Apple Silicon Mac, with:

- Localhost-only (`127.0.0.1`) SSH access configured with an SSH alias (`ac-server` by default).
- A student-selected macOS folder shared via UTM VirtFS/9p and mounted inside Ubuntu at **`/mnt/utm`** with verified normal-user read/write access (using `bindfs` fallback if UID/GID mismatch prevents normal-user writes).
- Verified `x86_64` assembly development toolchain (`nasm`, `gcc`, `libc6-dev`, `binutils`).
- Optional VS Code Remote-SSH setup if approved by the student.
- Clear distinction between **Base Linux development environment ready** and **Complete course-specific toolchain ready** (when course-restricted files such as `libio.a`, `io.inc`, `nlink`, and `actest` are supplied by the student).

### 1.2. Strict Terminal-Only Policy

All operations **MUST** use terminal commands or supported programmatic interfaces.

**Permitted mechanisms:**
- POSIX/zsh/bash shell commands (accounting for BSD vs. GNU differences on macOS).
- `osascript` using UTM's documented AppleScript dictionary (`UTM.sdef`).
- UTM's `utmctl` CLI (`/Applications/UTM.app/Contents/MacOS/utmctl`).
- Supported QEMU configuration properties exposed by UTM.
- Ubuntu Subiquity Autoinstall and cloud-init `NoCloud` data sources.
- OpenSSH (`ssh`, `ssh-keygen`, `ssh-keyscan`, `scp`) and `qemu-guest-agent` via `utmctl exec`.
- Supported package managers (`apt`, Homebrew if already present or approved).
- Supported application CLIs (`code`, `hdiutil`, `codesign`, `spctl`).
- Temporary locally generated scripts stored in a unique temp directory.

**Strictly prohibited:**
- Screenshot-driven computer interaction or visual computer-use agents.
- Simulated mouse clicks (`input mouse click` or Accessibility/CGEvent clicks).
- GUI scripting through `System Events`.
- Accessibility-based GUI manipulation.
- Simulated keyboard navigation through Ubuntu installer screens (`input keystroke` / `input scan code` to step through Subiquity menus).
- Browser-based computer-control automation.
- Bypassing macOS Gatekeeper, TCC/Automation permissions, or administrator authorization prompts.

**Stop-and-explain rule:**
- macOS security dialogs (Gatekeeper, Automation consent for Terminal -> UTM, Files & Folders access, `sudo` password) may require the student's manual approval. Explain the prompt in Hungarian and wait for the student to approve it.
- If an essential step cannot be performed through a verified programmatic interface on the student's macOS/UTM version, **stop at that step**, explain the exact minimal manual action needed in Hungarian, wait for confirmation, and then re-verify programmatically. Never silently substitute GUI automation.

### 1.3. Safety and Privacy Guardrails

- **Never** read private SSH keys (`~/.ssh/id_*` without `.pub`), unrelated personal files, browser profiles, keychains, or credentials.
- **Never** ask the student to paste passwords or private keys into the AI conversation.
- **Never** modify or delete unrelated existing UTM VMs. Always identify the target VM by its **UUID**.
- **Never** overwrite existing student coursework, existing SSH private keys, or unrelated `~/.ssh/config` blocks.
- **Never** share the student's entire home directory (`~`), filesystem root (`/`), or unrelated personal folders by default.
- **Never** use `chmod 777`, recursive `chown`, or broad permission changes over existing student files.
- **Never** fabricate, substitute, or download unknown executables for restricted university tools (`libio.a`, `io.inc`, `nlink`, `actest`).
- **Never** solve laboratory assignments or generate coursework during setup.
- **Never** claim the environment is ready if any mandatory acceptance criterion fails.

---

## 2. Authoritative Sources and Verification Matrix

### 2.1. Official References

| Component | Official Source | Compatibility / Version Basis |
| --- | --- | --- |
| UTM Documentation & Scripting | https://docs.getutm.app/ and https://docs.getutm.app/scripting/scripting/ | UTM 4.5+ (locally inspected: UTM 4.7.5, build 118) |
| UTM Upstream Source & Releases | https://github.com/utmapp/UTM and https://github.com/utmapp/UTM/releases | `UTM.sdef` bundled at `/Applications/UTM.app/Contents/Resources/UTM.sdef` |
| Ubuntu Server 24.04 LTS Releases | https://releases.ubuntu.com/24.04/ and https://ubuntu.com/download/server | Pinned release: `ubuntu-24.04.5-live-server-amd64.iso` (verified in live `SHA256SUMS`) |
| Subiquity Autoinstall Reference | https://canonical-subiquity.readthedocs-hosted.com/ | Autoinstall schema `version: 1`, `shutdown: poweroff`, `user-data` / `identity`, `storage` |
| cloud-init NoCloud Datasource | https://cloudinit.readthedocs.io/ | `CIDATA` volume label with `user-data` and `meta-data` |
| QEMU Documentation | https://www.qemu.org/docs/ | `qemu-system-x86_64`, `q35` machine, `virtio-9p-pci`, `-kernel`/`-initrd`/`-append` |
| `bindfs` Documentation | https://bindfs.org/ | `fuse.bindfs` with `map=`, `allow_other`, `x-systemd.requires-mounts-for=` |
| VS Code Remote - SSH | https://code.visualstudio.com/docs/remote/ssh | `code --install-extension ms-vscode-remote.remote-ssh`, `code --folder-uri` |
| OpenSSH & Apple macOS CLI | https://man.openbsd.org/ssh_config and Apple `man hdiutil`, `man codesign`, `man spctl`, `man osascript` | Native macOS BSD tools (`shasum -a 256`, `hdiutil makehybrid`, `lsof`, `nc`) |

### 2.2. Verification Status Matrix (Documented vs. Locally Verified vs. Untested End-to-End)

| Mechanism | Status | Notes |
| --- | --- | --- |
| UTM `UTM.sdef` properties (`make new virtual machine`, `qemu configuration`, `port forwards`, `directory share mode:VirtFS`, `serial ports`, `qemu additional arguments`, `update registry`) | **Locally verified** (UTM 4.7.5 build 118) | Inspected directly from `/Applications/UTM.app/Contents/Resources/UTM.sdef`. Note: `sdef /Applications/UTM.app` fails when only Command Line Tools (not full Xcode) are installed; read `UTM.sdef` directly from the app bundle instead. |
| `utmctl` subcommands (`list`, `status`, `start`, `stop --request/--force`, `attach`, `exec`, `delete`) | **Locally verified** (UTM 4.7.5 build 118) | Verified via `/Applications/UTM.app/Contents/MacOS/utmctl --help`. |
| UTM signature verification (`codesign --verify --deep --strict`, `spctl --assess --type execute`) | **Locally verified** on macOS | Confirmed `Notarized Developer ID` output on `/Applications/UTM.app`. |
| Ubuntu 24.04.5 LTS `SHA256SUMS` & GPG key `D94AA3F0EFE21092` | **Live-verified** (`releases.ubuntu.com/24.04/SHA256SUMS`) | `ubuntu-24.04.5-live-server-amd64.iso` SHA-256: `97f3d7ffb032c3eb3b23d2c8be9cc76e60c2c1f2c0146ba5ba9fe01cafae0fd8`. |
| macOS LibreSSL 3.3.6 lacking `openssl passwd -6` and Python 3.13+ lacking `crypt` | **Locally verified** on macOS | Do **not** rely on `/usr/bin/openssl passwd -6` or `python3 -c 'import crypt'`. Use SSH public-key auth with `user-data` (recommended) or Homebrew OpenSSL 3 / `mkpasswd`. |
| AppleScript VM creation + `update registry` + `qemu additional arguments` (`-kernel`/`-initrd`/`-append` with `file urls`) | **Documented in `UTM.sdef`, requires real-machine test** | Syntax verified with `osacompile` against UTM 4.7.5; end-to-end sandboxed `file urls` behavior for `-kernel`/`-initrd` across UTM versions must be verified during execution, with documented fallback (HTTP `nocloud-net` or `xorriso` ISO repack). |
| Subiquity Autoinstall unattended boot via direct kernel boot + `CIDATA` ISO + `shutdown: poweroff` | **Documented upstream, requires real-machine test** | YAML structure validated offline; live `casper` CD-ROM detection vs. `url=http://10.0.2.2:...` fallback should be monitored via PTTY serial console. |
| 9p mount + `bindfs` fallback + reboot persistence inside Ubuntu guest | **Documented upstream, requires real-machine test** | Standard Linux 9p + `fuse.bindfs` + `x-systemd.requires-mounts-for=` pattern; verify live inside guest. |

---

## 3. State Machine Overview and Persistence

The installation **MUST** proceed strictly through these 11 stages in order. Do **not** advance to the next stage until the current stage's verification commands pass.

```
DISCOVERY -> USER_INPUT -> PLAN_APPROVED -> HOST_PREPARED -> VM_CREATED
  -> UBUNTU_INSTALLED -> SSH_VERIFIED -> WORKSPACE_VERIFIED
  -> TOOLCHAIN_VERIFIED -> REBOOT_VERIFIED -> COMPLETE
```

### 3.1. Persistent State File (Resumable & Idempotent)

Store non-sensitive installation state in:

```bash
STATE_DIR="${HOME}/.local/state/ac-linux-setup"
STATE_FILE="${STATE_DIR}/state.json"
LOG_DIR="${STATE_DIR}/logs"
```

Create `STATE_DIR` and `LOG_DIR` with `chmod 700` only **after** `PLAN_APPROVED` (never write to the host during read-only `DISCOVERY`). Never store passwords or private keys in `state.json` or logs.

Record in `state.json`:
- `current_stage` (one of the 11 stage names)
- `vm_name`, `vm_uuid`
- `ubuntu_release`, `iso_path`
- `shared_dir_host`, `mount_point_guest` (`/mnt/utm`), `mount_mode` (`9p-direct` or `9p-bindfs`)
- `guest_user`, `guest_hostname`
- `ssh_alias`, `ssh_host_port`, `ssh_key_path` (path only, never key contents)
- `vscode_requested` (`true`/`false`)
- `created_artifacts` (list of temporary paths created by this run, for safe cleanup/rollback)
- `host_changes` (e.g., whether UTM was installed by this run, whether `~/.ssh/config` was edited, backup file paths)

### 3.2. Re-Run & Idempotency Policy

If `STATE_FILE` exists, or an existing UTM VM named `AC-Linux-Server` (or matching `ac-server` SSH alias) is found during `DISCOVERY`:
1. Inspect its actual live state (`utmctl status`, SSH connectivity, `/mnt/utm` mount, toolchain).
2. Report the findings in Hungarian and offer the student three clear options:
   - **Verify / Repair** the existing installation (resume from the first failing stage).
   - **Reuse** the existing VM and only configure missing pieces (e.g., `/mnt/utm`, SSH, VS Code).
   - **Create a separate VM** with a different name and port (never delete or overwrite the existing VM automatically).

### 3.3. Rollback Policy

If a stage fails unrecoverably and the student requests rollback:
- Reverse **only** changes recorded in `host_changes` / `created_artifacts` from the current run.
- Restore `~/.ssh/config` and `~/.ssh/known_hosts` from their timestamped backups if modified by this run.
- **Never** delete a failed VM automatically without explicit student approval.
- **Never** delete pre-existing student files, shared folder contents, or pre-existing SSH keys.

---

## 4. Stage-by-Stage Specification

---

### Stage 1: `DISCOVERY` (Mandatory Read-Only Preflight)

- **Preconditions:** The AI has cloned or downloaded this documentation repository into a unique temporary directory (e.g. `mktemp -d "${TMPDIR:-/tmp}/ac-docs.XXXXXX"`) and read both `AI_SETUP.md` and `README.md` completely.
- **Student approval required:** No (strictly read-only inspection).
- **Exact operations:** Run read-only native macOS commands. Do **not** install tools, create files in `$HOME`, or read private keys.

```bash
# 1. Host hardware, OS, user, disk, RAM
echo "=== SYSTEM ==="
uname -m
sw_vers
sysctl -n hw.ncpu
sysctl -n hw.memsize
vm_stat | head -n 10
df -h "$HOME"
id -un
printf 'HOME=%s\n' "$HOME"

# 2. Existing UTM installation, version, utmctl, and scripting dictionary
echo "=== UTM ==="
if [ -d "/Applications/UTM.app" ]; then
  defaults read /Applications/UTM.app/Contents/Info.plist CFBundleShortVersionString 2>/dev/null || true
  defaults read /Applications/UTM.app/Contents/Info.plist CFBundleVersion 2>/dev/null || true
  [ -x "/Applications/UTM.app/Contents/MacOS/utmctl" ] && echo "utmctl=present"
  [ -f "/Applications/UTM.app/Contents/Resources/UTM.sdef" ] && echo "utm_sdef=present"
  # Check key AppleScript capabilities without requiring full Xcode sdef
  grep -E 'name="(update registry|qemu additional arguments|port forwards|directory share mode)"' \
    /Applications/UTM.app/Contents/Resources/UTM.sdef 2>/dev/null || true
else
  echo "utm=not_installed"
fi

# 3. Existing UTM VMs (only if UTM is installed; may trigger Automation prompt if UTM is not running)
if [ -x "/Applications/UTM.app/Contents/MacOS/utmctl" ]; then
  /Applications/UTM.app/Contents/MacOS/utmctl list 2>&1 || true
fi

# 4. Existing Ubuntu ISO downloads
echo "=== ISOS ==="
find "$HOME/Downloads" "$HOME/Documents" -maxdepth 2 -iname "*ubuntu*24.04*amd64*.iso" 2>/dev/null || true

# 5. Available package managers and CLI tools (do NOT assume Homebrew, Git, Python, or GNU tools)
echo "=== TOOLS ==="
for tool in curl shasum hdiutil osascript osacompile ssh ssh-keygen ssh-keyscan lsof nc plutil python3 git brew gpg xorriso code; do
  if command -v "$tool" >/dev/null 2>&1; then
    printf '%s=%s\n' "$tool" "$(command -v "$tool")"
  else
    printf '%s=missing\n' "$tool"
  fi
done
[ -x "/Applications/Visual Studio Code.app/Contents/Resources/app/bin/code" ] && echo "vscode_app_cli=present"

# 6. Existing SSH config aliases and PUBLIC keys only (NEVER read private keys!)
echo "=== SSH ==="
ls -la "$HOME/.ssh"/*.pub 2>/dev/null || echo "no_public_keys"
if [ -f "$HOME/.ssh/config" ]; then
  grep -iE '^[[:space:]]*Host[[:space:]]+' "$HOME/.ssh/config" 2>/dev/null || true
fi

# 7. Check candidate localhost TCP ports (2222..2230)
echo "=== PORTS ==="
for p in 2222 2223 2224 2225; do
  if lsof -nP -iTCP:"$p" -sTCP:LISTEN >/dev/null 2>&1; then
    echo "port_${p}=in_use"
  else
    echo "port_${p}=free"
  fi
done

# 8. Existing course directories & previous setup state
echo "=== COURSE DIRS & STATE ==="
for d in "$HOME/Documents/AC-Labor" "$HOME/Documents/Ubuntu-server"; do
  [ -d "$d" ] && printf 'dir_exists=%s\n' "$d"
done
[ -f "$HOME/.local/state/ac-linux-setup/state.json" ] && echo "previous_state=present"
```

- **Expected outputs:** Complete inventory of host architecture (`arm64`), macOS version, RAM (bytes), free disk space, UTM version and scripting capabilities, existing VMs, existing ISOs, CLI tools, public SSH keys, SSH host aliases, free localhost port, VS Code presence, and any prior installation state.
- **Verification commands:** Confirm `uname -m` is `arm64` (if `x86_64`, inform the student that x86_64 emulation is unnecessary on Intel Macs and ask how to proceed) and free disk space on `$HOME` is at least 20 GiB (recommended: 30+ GiB).
- **Success criteria:** All 16 preflight items determined without modifying the host system.
- **Failure conditions:**
  - Host has < 15 GiB free disk space (cannot safely download ~3 GiB ISO + create growing Ubuntu disk).
  - No internet access and no local Ubuntu 24.04 amd64 ISO / UTM installer.
- **Recovery instructions:** Inform the student in Hungarian about disk space or network prerequisites and pause until resolved.

#### Resource Auto-Sizing Rules (computed from `DISCOVERY`)

| Host RAM (`hw.memsize`) | Recommended VM RAM | Recommended CPU Cores | Virtual Disk (Dynamic qcow2) |
| --- | --- | --- | --- |
| 8 GiB | `3072` MiB (3 GiB) | `min(4, hw.ncpu / 2)` (at least 2) | `65536` MiB (64 GiB) |
| 16 GiB | `4096` MiB (4 GiB) | `4` | `65536` MiB (64 GiB) |
| 24 GiB+ | `4096`–`6144` MiB | `4` | `65536` MiB (64 GiB) |

---

### Stage 2: `USER_INPUT` (Mandatory Student Questionnaire)

- **Preconditions:** `DISCOVERY` succeeded.
- **Student approval required:** Yes (student provides answers or accepts recommended defaults).
- **Exact operations:** Ask the student **all** required questions **in a single grouped Hungarian message**, offering a one-reply beginner option ("Válaszolj egyszerűen: **alapértelmezett** / **OK**, ha az ajánlott értékeket elfogadod").

Collect:
1. **Megosztott macOS mappa (Shared directory):** Default `~/Documents/AC-Labor` (or existing `~/Documents/Ubuntu-server` if detected). Refuse `~`, `/`, `/Users`, `/Applications`, or `/System` unless explicitly justified and confirmed.
2. **Ubuntu felhasználónév (Ubuntu username):** Lowercase POSIX username (`^[a-z_][a-z0-9_-]{0,31}$`), e.g. derived from `id -un` (lowercased/sanitized).
3. **VM neve (VM name):** Default `AC-Linux-Server` (if already taken, propose `AC-Linux-Server-2` or ask whether to repair/reuse the existing VM).
4. **Memória, CPU és lemezméret:** Present the auto-sized defaults (e.g., 4096 MiB RAM, 4 vCPU, 64 GiB dynamic disk).
5. **VS Code Remote - SSH integráció:** Default `Igen` if VS Code is installed, `Nem` otherwise.
6. **Tantárgyi eszközök (`libio.a`, `io.inc`, `nlink`, `actest`):** Note that these are **not** included in this GitHub repository; ask if the student already has authorized local copies (and their path) or wants to install only the base Linux + NASM/GCC/binutils environment for now.
7. **SSH kulcs választás (ha már létezik `~/.ssh/*.pub`):** Ask whether to create a dedicated key `~/.ssh/id_ed25519_ac_server` (recommended) or reuse an existing public key.

**Path validation & normalization (supports spaces, Unicode, and Hungarian accented characters such as `áéíóöőúüű`):**
- Expand leading `~/` safely using `"$HOME"`.
- Resolve parent directory with `cd` + `pwd -P` (without failing if the leaf directory does not exist yet).
- Always double-quote `"$SHARED_DIR"` in every shell command and pass it as an AppleScript `POSIX file` argument (never unquoted string interpolation).
- Never delete or overwrite existing files in `"$SHARED_DIR"`.

- **Expected outputs:** Validated configuration variables for all decisions.
- **Verification commands:** Validate username regex (`^[a-z_][a-z0-9_-]{0,31}$`), verify `"$SHARED_DIR"` is not `$HOME` or `/`, verify chosen SSH port is free.
- **Success criteria:** Every required input is collected and validated.
- **Failure conditions:** Invalid username, forbidden shared path (`/` or `$HOME`), or contradictory input.
- **Recovery instructions:** Explain the issue briefly in Hungarian and re-ask only the invalid field.

---

### Stage 3: `PLAN_APPROVED` (Installation Plan and Explicit Approval Gate)

- **Preconditions:** `USER_INPUT` succeeded.
- **Student approval required:** **YES (MANDATORY GATE)**. Do **not** make any system changes before explicit approval.
- **Exact operations:** Present a clear Hungarian summary containing **all 14 items**:
  1. **Ubuntu verzió:** Ubuntu Server 24.04.5 LTS (`amd64` / `x86_64`).
  2. **UTM döntés:** Reuse existing `/Applications/UTM.app` (version X.Y.Z) OR install official UTM (`UTM.dmg` / Homebrew Cask).
  3. **VM név és tárolási hely:** e.g., `AC-Linux-Server` in `~/Library/Containers/com.utmapp.UTM/Data/Documents/`.
  4. **Architektúra és backend:** `x86_64` emulation via UTM **QEMU** backend (`machine: q35`, `hypervisor: false`, `uefi: true`).
  5. **Erőforrások:** RAM (MiB), CPU cores, 64 GiB dynamic qcow2 disk.
  6. **Megosztott macOS mappa:** Normalized path (e.g. `/Users/<user>/Documents/AC-Labor`).
  7. **Ubuntu csatolási pont:** `/mnt/utm` (VirtFS/9p tag `share`, with `bindfs` fallback if needed).
  8. **Ubuntu felhasználónév és hostnév:** `<guest_user>`, `<guest_hostname>` (default `ac-server`).
  9. **SSH hitelesítés:** Dedicated Ed25519 SSH key (`~/.ssh/id_ed25519_ac_server`), password SSH login disabled (`allow-pw: false`).
  10. **SSH port és alias:** `127.0.0.1:<port>` (default `2222`) -> guest `:22`, SSH alias `ac-server`.
  11. **Telepítendő csomagok/alkalmazások:** Guest: `openssh-server`, `qemu-guest-agent`, `nasm`, `gcc`, `libc6-dev`, `binutils`, `bindfs` (if fallback needed). Host: UTM (only if missing), VS Code `ms-vscode-remote.remote-ssh` (only if approved).
  12. **Módosítandó meglévő fájlok:** `~/.ssh/config` (scoped `ac-server` block, backed up first), `~/.ssh/known_hosts` (only verified `[127.0.0.1]:<port>` entry), `~/.local/state/ac-linux-setup/state.json`.
  13. **Letöltések és helyigény:** Ubuntu 24.04.5 ISO (~3.1 GB), UTM DMG (~400 MB if needed), initial VM disk (~4–6 GB, grows up to 64 GiB max).
  14. **Ismert korlátok / manuális jóváhagyások:** First-time macOS Automation permission dialog (Terminal -> UTM), Gatekeeper/administrator prompt if installing UTM, x86_64 emulation install time (~10–25 min depending on Apple Silicon model), and any missing course-specific files (`libio.a`, `io.inc`, `nlink`, `actest`).

- **Success criteria:** Explicit student confirmation (e.g., "Igen", "Mehet", "Jóváhagyom").
- **Failure conditions:** Student declines or requests changes.
- **Recovery instructions:** Return to `USER_INPUT` to adjust parameters, or exit cleanly without touching the system. If any later stage requires a **materially different** change from the approved plan, pause and request additional approval.

---

### Stage 4: `HOST_PREPARED` (UTM, ISO, Checksums, SSH Key, and Seed Media)

- **Preconditions:** `PLAN_APPROVED` passed.
- **Student approval required:** Only if macOS prompts for administrator password (installing UTM to `/Applications`) or Automation consent.
- **Exact operations:**

#### 4.1. Initialize State, Temp Workspace, and Shared Directory

```bash
STATE_DIR="${HOME}/.local/state/ac-linux-setup"
mkdir -p "${STATE_DIR}/logs"
chmod 700 "${STATE_DIR}"

WORK_DIR="$(mktemp -d "${TMPDIR:-/tmp}/ac-setup.XXXXXX")"
chmod 700 "${WORK_DIR}"

# Create shared directory if it does not exist (preserves all existing files)
mkdir -p "${SHARED_DIR}"
```

#### 4.2. Install or Verify UTM

If `/Applications/UTM.app` is missing:
- **Method 1 (if Homebrew is installed):** `brew install --cask utm`
- **Method 2 (native macOS, no Homebrew required):**
```bash
curl -fL --retry 3 --retry-delay 5 -o "${WORK_DIR}/UTM.dmg" \
  "https://github.com/utmapp/UTM/releases/latest/download/UTM.dmg"
UTM_MNT="${WORK_DIR}/utm-dmg"
mkdir -p "${UTM_MNT}"
hdiutil attach -readonly -nobrowse -mountpoint "${UTM_MNT}" "${WORK_DIR}/UTM.dmg"
cp -R "${UTM_MNT}/UTM.app" /Applications/UTM.app
hdiutil detach "${UTM_MNT}"
```

Verify UTM code signature and notarization (mandatory for both existing and newly installed UTM):
```bash
codesign --verify --deep --strict /Applications/UTM.app
spctl --assess --type execute /Applications/UTM.app
```

Verify UTM scripting dictionary supports required properties:
```bash
UTM_SDEF="/Applications/UTM.app/Contents/Resources/UTM.sdef"
test -f "${UTM_SDEF}"
grep -q 'name="directory share mode"' "${UTM_SDEF}"
grep -q 'name="port forwards"' "${UTM_SDEF}"
grep -q 'name="update registry"' "${UTM_SDEF}"
grep -q 'name="qemu additional arguments"' "${UTM_SDEF}"
```
*(If an older UTM < 4.5 is installed and lacks these properties, ask the student for approval to upgrade UTM rather than hacking `config.plist`.)*

#### 4.3. Download and Verify Ubuntu Server 24.04.5 LTS (`amd64`) ISO

```bash
ISO_DIR="${WORK_DIR}/iso"
mkdir -p "${ISO_DIR}"
UBUNTU_BASE="https://releases.ubuntu.com/24.04"
ISO_NAME="ubuntu-24.04.5-live-server-amd64.iso"

# Reuse an already-downloaded ISO if its checksum matches; otherwise download
curl -fsSL -o "${ISO_DIR}/SHA256SUMS" "${UBUNTU_BASE}/SHA256SUMS"
curl -fsSL -o "${ISO_DIR}/SHA256SUMS.gpg" "${UBUNTU_BASE}/SHA256SUMS.gpg"

# Optional GPG signature verification if gpg is installed
if command -v gpg >/dev/null 2>&1; then
  GNUPGHOME="${WORK_DIR}/gnupg"
  mkdir -p "${GNUPGHOME}" && chmod 700 "${GNUPGHOME}"
  export GNUPGHOME
  gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys D94AA3F0EFE21092 || true
  gpg --batch --verify "${ISO_DIR}/SHA256SUMS.gpg" "${ISO_DIR}/SHA256SUMS"
fi

# Download ISO if not reusing a verified existing copy
if [ ! -f "${ISO_PATH:-}" ]; then
  ISO_PATH="${ISO_DIR}/${ISO_NAME}"
  curl -fL --retry 3 --retry-delay 5 -C - -o "${ISO_PATH}" "${UBUNTU_BASE}/${ISO_NAME}"
fi

# Verify SHA-256 using native macOS shasum (BSD-safe; sha256sum is not native on macOS)
EXPECTED_SHA="$(awk -v f="*${ISO_NAME}" '$2 == f { print $1 }' "${ISO_DIR}/SHA256SUMS")"
ACTUAL_SHA="$(shasum -a 256 "${ISO_PATH}" | awk '{ print $1 }')"
test -n "${EXPECTED_SHA}" && test "${EXPECTED_SHA}" = "${ACTUAL_SHA}"
```

#### 4.4. Prepare Dedicated SSH Key (Never Overwrite Existing Keys)

```bash
mkdir -p "${HOME}/.ssh"
chmod 700 "${HOME}/.ssh"
SSH_KEY_PATH="${HOME}/.ssh/id_ed25519_ac_server"
if [ ! -f "${SSH_KEY_PATH}" ]; then
  ssh-keygen -t ed25519 -N "" -C "ac-server-$(id -un)@$(scutil --get LocalHostName 2>/dev/null || hostname -s)" -f "${SSH_KEY_PATH}"
fi
chmod 600 "${SSH_KEY_PATH}"
chmod 644 "${SSH_KEY_PATH}.pub"
SSH_PUBKEY="$(cat "${SSH_KEY_PATH}.pub")"
```

#### 4.5. Extract Kernel & Initrd for Noninteractive Autoinstall Boot

```bash
ISO_MNT="${WORK_DIR}/ubuntu-iso-mnt"
BOOT_DIR="${WORK_DIR}/boot"
mkdir -p "${ISO_MNT}" "${BOOT_DIR}"
hdiutil attach -readonly -nobrowse -mountpoint "${ISO_MNT}" "${ISO_PATH}"
cp "${ISO_MNT}/casper/vmlinuz" "${BOOT_DIR}/vmlinuz"
cp "${ISO_MNT}/casper/initrd" "${BOOT_DIR}/initrd"
hdiutil detach "${ISO_MNT}"
test -s "${BOOT_DIR}/vmlinuz" && test -s "${BOOT_DIR}/initrd"
```

#### 4.6. Generate and Validate Subiquity Autoinstall `NoCloud` Seed ISO

Create `${WORK_DIR}/seed/meta-data` and `${WORK_DIR}/seed/user-data`.

**`meta-data` template:**
```yaml
instance-id: ac-linux-server-01
local-hostname: ac-server
```

**`user-data` template (SSH public-key authentication; omits `identity` in favor of `user-data` per Subiquity docs so no plaintext password or unsupported macOS `openssl passwd -6` is required):**
```yaml
#cloud-config
autoinstall:
  version: 1
  locale: en_US.UTF-8
  keyboard:
    layout: us
    variant: ""
  refresh-installer:
    update: false
  network:
    version: 2
    ethernets:
      id0:
        match:
          driver: virtio_net
        dhcp4: true
  storage:
    layout:
      name: direct
  ssh:
    install-server: true
    allow-pw: false
    authorized-keys:
      - "__SSH_PUBKEY__"
  packages:
    - openssh-server
    - qemu-guest-agent
    - nasm
    - gcc
    - libc6-dev
    - binutils
  user-data:
    hostname: __GUEST_HOSTNAME__
    manage_etc_hosts: true
    disable_root: true
    users:
      - name: __GUEST_USER__
        gecos: "__GUEST_USER__"
        groups: [adm, sudo]
        shell: /bin/bash
        lock_passwd: true
        sudo: ["ALL=(ALL) NOPASSWD:ALL"]
        ssh_authorized_keys:
          - "__SSH_PUBKEY__"
  late-commands:
    - curtin in-target --target=/target -- systemctl enable ssh qemu-guest-agent
    - curtin in-target --target=/target -- mkdir -p /mnt/utm
    - curtin in-target --target=/target -- chmod 0555 /mnt/utm
  shutdown: poweroff
```

> **Note on passwords and `sudo`:**
> - macOS ships LibreSSL (`/usr/bin/openssl`), which does **not** support `openssl passwd -6`, and Python 3.13+ removed the `crypt` module. Therefore, SSH key auth with `lock_passwd: true` and `NOPASSWD:ALL` is the most reliable, cross-version macOS approach that never exposes passwords in chat or shell history.
> - If the student later wants a local console/sudo password, they can set it interactively after setup via `ssh -t ac-server "sudo passwd ${GUEST_USER}"` and optionally remove the `NOPASSWD` rule in `/etc/sudoers.d/90-cloud-init-users`.
> - If the student explicitly requests a password during install AND Homebrew OpenSSL 3 (`$(brew --prefix openssl@3)/bin/openssl passwd -6`) or `mkpasswd` is available, generate the hash interactively via `/dev/tty` into a `0600` temp file (never printed to stdout/AI) and populate `identity.password` instead.

**Validate `user-data` before creating `seed.iso`:**
1. Verify `#cloud-config` header is on line 1.
2. Parse YAML strictly (e.g., via `python3 -c 'import yaml, sys; ...'` if PyYAML is installed, or fetch Subiquity's official validator `https://raw.githubusercontent.com/canonical/subiquity/main/scripts/validate-autoinstall-user-data.py` + schema if `python3` + `jsonschema` are available).
3. Verify no unreplaced `__PLACEHOLDER__` tokens remain.

**Create `CIDATA` Seed ISO using native macOS `hdiutil` (no third-party `xorriso` or `mkisofs` needed):**
```bash
SEED_ISO="${WORK_DIR}/seed.iso"
hdiutil makehybrid -o "${SEED_ISO}" -iso -joliet -default-volume-name CIDATA "${WORK_DIR}/seed"
test -s "${SEED_ISO}"
```

- **Verification commands:** `codesign --verify --deep --strict /Applications/UTM.app`, SHA-256 equality check, `test -s "${SEED_ISO}"`, `test -s "${BOOT_DIR}/vmlinuz"`, `test -s "${BOOT_DIR}/initrd"`.
- **Success criteria:** UTM verified, ISO checksum verified, SSH key ready, kernel/initrd extracted, `user-data` validated, `seed.iso` created with `CIDATA` volume label.
- **Failure conditions:** Checksum mismatch, invalid signature, `hdiutil` failure, YAML validation error.
- **Recovery instructions:** Re-download corrupted artifacts (max 2 retries); if checksum still fails, stop and report the mismatch.

---

### Stage 5: `VM_CREATED` (Programmatic UTM VM Provisioning)

- **Preconditions:** `HOST_PREPARED` passed.
- **Student approval required:** Only if macOS shows the first-time Automation permission dialog ("Terminal wants to control UTM").
- **Exact operations:** Create the QEMU `x86_64` VM using UTM's documented AppleScript API (`UTM.sdef`), attach the virtual disk + Ubuntu ISO + `CIDATA` seed ISO, configure `Emulated VLAN` with localhost-only (`127.0.0.1`) SSH port forwarding, configure a PTTY serial port for nonvisual diagnostics, set `directory share mode:VirtFS`, bind the student's shared folder via `update registry`, and pass temporary direct-kernel-boot arguments via `qemu additional arguments`.

Save and run this temporary AppleScript (`${WORK_DIR}/create_vm.applescript`) via `osascript`:

```applescript
on run argv
    set vmName to item 1 of argv
    set ramMiB to (item 2 of argv) as integer
    set cpuCount to (item 3 of argv) as integer
    set diskMiB to (item 4 of argv) as integer
    set sshHostPort to (item 5 of argv) as integer
    set ubuntuIsoPath to item 6 of argv
    set seedIsoPath to item 7 of argv
    set sharedDirPath to item 8 of argv
    set vmlinuzPath to item 9 of argv
    set initrdPath to item 10 of argv
    set kernelAppend to item 11 of argv

    tell application "UTM"
        -- Ensure no duplicate VM with the same name exists
        repeat with existingVM in virtual machines
            if (name of existingVM) is vmName then
                error "VM already exists with name: " & vmName
            end if
        end repeat

        set ubuntuIsoFile to POSIX file ubuntuIsoPath
        set seedIsoFile to POSIX file seedIsoPath
        set sharedDirFile to POSIX file sharedDirPath
        set vmlinuzFile to POSIX file vmlinuzPath
        set initrdFile to POSIX file initrdPath

        set newVM to make new virtual machine with properties {backend:qemu, configuration:{¬
            name:vmName, ¬
            architecture:"x86_64", ¬
            machine:"q35", ¬
            memory:ramMiB, ¬
            cpu cores:cpuCount, ¬
            hypervisor:false, ¬
            uefi:true, ¬
            directory share mode:VirtFS, ¬
            drives:{¬
                {removable:false, interface:VirtIO, guest size:diskMiB, raw:false}, ¬
                {removable:true, interface:USB, source:ubuntuIsoFile}, ¬
                {removable:true, interface:USB, source:seedIsoFile}¬
            }, ¬
            network interfaces:{¬
                {mode:emulated, port forwards:{¬
                    {protocol:TCP, host address:"127.0.0.1", host port:sshHostPort, guest address:"", guest port:22}¬
                }}¬
            }, ¬
            serial ports:{¬
                {interface:ptty}¬
            }, ¬
            qemu additional arguments:{¬
                {argument string:"-kernel", file urls:{}}, ¬
                {argument string:vmlinuzPath, file urls:{vmlinuzFile}}, ¬
                {argument string:"-initrd", file urls:{}}, ¬
                {argument string:initrdPath, file urls:{initrdFile}}, ¬
                {argument string:"-append", file urls:{}}, ¬
                {argument string:kernelAppend, file urls:{}}¬
            }¬
        }}

        -- Bind the VirtFS shared directory with macOS security-scoped bookmark
        update registry newVM with {sharedDirFile}

        return id of newVM
    end tell
end run
```

Invoke with:
```bash
KERNEL_APPEND="autoinstall ds=nocloud console=ttyS0,115200n8 ---"
VM_UUID="$(osascript "${WORK_DIR}/create_vm.applescript" \
  "${VM_NAME}" "${VM_RAM_MIB}" "${VM_CPUS}" "65536" "${SSH_HOST_PORT}" \
  "${ISO_PATH}" "${SEED_ISO}" "${SHARED_DIR}" \
  "${BOOT_DIR}/vmlinuz" "${BOOT_DIR}/initrd" "${KERNEL_APPEND}")"
```

> **Important notes on UTM version compatibility:**
> - Always store and address the VM by `${VM_UUID}` in all subsequent commands.
> - **Do not** blindly edit `config.plist`. Only if `osascript` reports an unsupported property on a specific UTM version should you inspect the VM's `configuration` record via AppleScript first; if a `config.plist` edit is ever unavoidable, require a stopped VM, a backup copy (`cp config.plist config.plist.bak`), explicit version check, and AppleScript reload verification.

- **Expected outputs:** A valid UUID string (e.g. `XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX`).
- **Verification commands:**
```bash
/Applications/UTM.app/Contents/MacOS/utmctl status "${VM_UUID}"
osascript -e "tell application \"UTM\" to get {name, backend, status} of virtual machine id \"${VM_UUID}\""
```
- **Success criteria:** VM exists with `${VM_UUID}`, `backend` is `qemu`, `status` is `stopped`, and `configuration` reflects `x86_64`, `VirtFS`, `emulated` network with `127.0.0.1:<port> -> :22`, and PTTY serial port.
- **Failure conditions:** AppleScript error (e.g., Automation permission denied `-1743`, duplicate name, unsupported property).
- **Recovery instructions:**
  - Error `-1743`: Ask the student in Hungarian to enable Terminal -> UTM in *System Settings -> Privacy & Security -> Automation*, then re-run.
  - If UTM rejects `qemu additional arguments` with `file urls` on a specific UTM version: fall back to **Method B (Repacked ISO with `xorriso`)** if `xorriso` is available, or stop and explain the minimal manual step.

---

### Stage 6: `UBUNTU_INSTALLED` (Unattended Installation & Media Detachment)

- **Preconditions:** `VM_CREATED` passed.
- **Student approval required:** No (unless fallback requires student action).
- **Exact operations:**

#### 6.1. Start VM and Monitor Serial Console + Bounded Status Polling

```bash
/Applications/UTM.app/Contents/MacOS/utmctl start "${VM_UUID}" --hide

# Query the PTTY device path for nonvisual serial logging (bounded, non-blocking)
sleep 3
SERIAL_TTY="$(osascript -e "tell application \"UTM\" to get address of serial port 1 of virtual machine id \"${VM_UUID}\"" 2>/dev/null || true)"
```

Capture serial output in the background to `${LOG_DIR}/install-serial.log` (if `${SERIAL_TTY}` is a valid `/dev/ttys*` path) so you can inspect boot progress, `casper` ISO detection, and Subiquity logs without any GUI.

Poll `utmctl status "${VM_UUID}"` every 20 seconds with a **hard timeout of 45 minutes** (135 iterations; x86_64 emulation on Apple Silicon typically takes 10–25 minutes):
- Because `user-data` specifies `shutdown: poweroff`, successful installation ends with the VM transitioning cleanly to **`stopped`** — preventing endless installer reboot loops!
- Watch `${LOG_DIR}/install-serial.log` for fatal installer errors (`Subiquity` crash, `unable to find a medium containing a live file system`, or `cloud-init` schema error). If a fatal error appears for > 2 minutes, stop the VM immediately (`utmctl stop "${VM_UUID}" --force`) rather than waiting 45 minutes.

> **Fallback if `casper` cannot locate the live ISO during direct kernel boot:**
> If the serial log reports `unable to find a medium containing a live file system`:
> 1. Stop the VM (`utmctl stop "${VM_UUID}" --force`).
> 2. Start a temporary localhost HTTP server (`python3 -m http.server <free_http_port> --bind 127.0.0.1 --directory "${WORK_DIR}/iso"`) and pass `url=http://10.0.2.2:<free_http_port>/${ISO_NAME} autoinstall cloud-config-url=/dev/null ds=nocloud console=ttyS0,115200n8 ---` in `qemu additional arguments` (in QEMU Emulated VLAN / SLIRP, `10.0.2.2` reaches host `127.0.0.1`).
> 3. Restart the VM and monitor again. Stop the temporary HTTP server once installation finishes.

#### 6.2. Detach Installation Media & Remove Temporary Kernel Boot Arguments

**Only after confirming installation completed** (VM is `stopped` AND serial log shows Subiquity completion / `Power down`, not an early crash):

Run `${WORK_DIR}/detach_install_media.applescript`:
```applescript
on run argv
    set vmId to item 1 of argv
    tell application "UTM"
        set targetVM to virtual machine id vmId
        if (status of targetVM) is not stopped then
            error "VM must be stopped before updating configuration"
        end if
        set cfg to configuration of targetVM

        -- Keep only non-removable drives (the installed VirtIO virtual disk)
        set keptDrives to {}
        repeat with d in (drives of cfg)
            if (removable of d) is false then
                set end of keptDrives to d
            end if
        end repeat
        set drives of cfg to keptDrives

        -- Clear temporary -kernel / -initrd / -append arguments so VM boots from disk
        set qemu additional arguments of cfg to {}

        update configuration targetVM with cfg
    end tell
end run
```

#### 6.3. Boot Installed OS from Virtual Disk

```bash
/Applications/UTM.app/Contents/MacOS/utmctl start "${VM_UUID}" --hide
```

Wait (bounded polling, max 5 minutes, every 5 seconds) until `127.0.0.1:${SSH_HOST_PORT}` accepts TCP connections (`nc -z 127.0.0.1 "${SSH_HOST_PORT}"`) or `utmctl exec "${VM_UUID}" --cmd /bin/true` succeeds.

- **Expected outputs:** VM shuts down cleanly after install, ISOs and direct-kernel args are removed, VM boots from its VirtIO disk, and guest SSH port responds on `127.0.0.1:${SSH_HOST_PORT}`.
- **Verification commands:**
  - `osascript` confirms `count of drives` == 1 (non-removable VirtIO disk) and `count of qemu additional arguments` == 0.
  - `utmctl status "${VM_UUID}"` returns `started`.
  - `nc -z -w 3 127.0.0.1 "${SSH_HOST_PORT}"` succeeds.
- **Success criteria:** Installed Ubuntu Server boots cleanly from its virtual disk with no installer media attached.
- **Failure conditions:** Timeout (> 45 min), Subiquity error in serial log, or guest fails to boot from disk after detaching ISOs.
- **Recovery instructions:** Inspect `${LOG_DIR}/install-serial.log` for the exact failure. Do not blindly retry more than once; report the exact error to the student and ask before resetting or deleting the VM.

---

### Stage 7: `SSH_VERIFIED` (Trusted Host Key, Scoped Config, Noninteractive Access)

- **Preconditions:** `UBUNTU_INSTALLED` passed and `127.0.0.1:${SSH_HOST_PORT}` is listening.
- **Student approval required:** No (already approved in `PLAN_APPROVED`).
- **Exact operations:**

#### 7.1. Verify Guest SSH Host Key via Trusted Out-of-Band Channel

Do **not** use `StrictHostKeyChecking=no` globally and do **not** blindly delete `~/.ssh/known_hosts`.

Retrieve the guest's real Ed25519 host public key directly from inside the VM via `utmctl exec` (using `qemu-guest-agent`, which was installed by Autoinstall):

```bash
GUEST_HOST_PUBKEY="$(/Applications/UTM.app/Contents/MacOS/utmctl exec "${VM_UUID}" --cmd /bin/cat /etc/ssh/ssh_host_ed25519_key.pub 2>/dev/null | awk '{print $1, $2}' || true)"
```

- **If `utmctl exec` returns the key:** Cross-check it against `ssh-keyscan -t ed25519 -p "${SSH_HOST_PORT}" 127.0.0.1`, back up `~/.ssh/known_hosts` if it exists, remove only an old stale entry for `[127.0.0.1]:${SSH_HOST_PORT}` if and only if the student approved replacing it, and append `[127.0.0.1]:${SSH_HOST_PORT} ${GUEST_HOST_PUBKEY}` to `~/.ssh/known_hosts`.
- **Fallback if `qemu-guest-agent` is not yet responding:** Read the host key fingerprint from the VM's PTTY serial console or ask the student to verify the displayed `SHA256:...` fingerprint before adding `[127.0.0.1]:${SSH_HOST_PORT}` to `~/.ssh/known_hosts`.

#### 7.2. Add Narrowly Scoped Block to `~/.ssh/config`

Back up `~/.ssh/config` first (if it exists):
```bash
if [ -f "${HOME}/.ssh/config" ]; then
  cp "${HOME}/.ssh/config" "${STATE_DIR}/ssh_config.bak.$(date +%Y%m%d%H%M%S)"
fi
```

Check for alias conflict before writing: if `grep -iE "^[[:space:]]*Host[[:space:]]+.*\b${SSH_ALIAS}\b" "${HOME}/.ssh/config"` matches an unrelated host, use a non-conflicting alias approved by the student.

Append (or update idempotently between `# BEGIN ac-server` / `# END ac-server` markers):
```ssh-config
# BEGIN ac-server (managed by ac-linux-setup)
Host ac-server
    HostName 127.0.0.1
    Port 2222
    User <guest_user>
    IdentityFile ~/.ssh/id_ed25519_ac_server
    IdentitiesOnly yes
    StrictHostKeyChecking yes
# END ac-server (managed by ac-linux-setup)
```
Ensure permissions: `chmod 600 "${HOME}/.ssh/config"`.

- **Expected outputs:** `ssh -G "${SSH_ALIAS}"` resolves `hostname 127.0.0.1`, `port ${SSH_HOST_PORT}`, `user ${GUEST_USER}`, `identityfile ...`.
- **Verification commands:**
```bash
ssh -G "${SSH_ALIAS}" | grep -E '^(hostname|port|user|identityfile|identitiesonly|stricthostkeychecking) '
ssh -o BatchMode=yes -o ConnectTimeout=10 "${SSH_ALIAS}" true
ssh -o BatchMode=yes -o ConnectTimeout=10 "${SSH_ALIAS}" 'hostname && id -un && uname -m'
```
- **Success criteria:**
  - `ssh -o BatchMode=yes -o ConnectTimeout=10 "${SSH_ALIAS}" true` exits `0`.
  - Guest reports expected hostname, `${GUEST_USER}`, and `x86_64`.
  - Port forwarding is bound only to `127.0.0.1` (`lsof -nP -iTCP:"${SSH_HOST_PORT}" -sTCP:LISTEN` shows `127.0.0.1`, not `*`).
- **Failure conditions:** Connection refused, permission denied (publickey), host key mismatch, or non-localhost bind.
- **Recovery instructions:** Check VM status, verify `sshd` is active via `utmctl exec`, verify `~/.ssh/config` permissions (`600`), and never weaken `StrictHostKeyChecking`.

---

### Stage 8: `WORKSPACE_VERIFIED` (Mandatory VirtFS `/mnt/utm` + `bindfs` Fallback)

- **Preconditions:** `SSH_VERIFIED` passed.
- **Student approval required:** No (already approved in `PLAN_APPROVED`).
- **Exact operations:**

#### 8.1. Verify Kernel 9p Support and Guard Unmounted `/mnt/utm`

```bash
ssh -o BatchMode=yes "${SSH_ALIAS}" '
  set -euo pipefail
  sudo modprobe 9p 9pnet_virtio || true
  grep -q 9p /proc/filesystems
  sudo mkdir -p /mnt/utm
  # Prevent accidental writes into /mnt/utm if unmounted
  if ! mountpoint -q /mnt/utm; then
    sudo chmod 0555 /mnt/utm
  fi
'
```

#### 8.2. Back Up `/etc/fstab` and Try Direct 9p Mount First

Inspect existing `/etc/fstab` and mounts; back up `/etc/fstab` once before editing:
```bash
ssh -o BatchMode=yes "${SSH_ALIAS}" '
  set -euo pipefail
  sudo cp /etc/fstab "/etc/fstab.bak.$(date +%Y%m%d%H%M%S)"
  if ! grep -Eq "^[[:space:]]*share[[:space:]]+/mnt/utm[[:space:]]+9p" /etc/fstab; then
    echo "share /mnt/utm 9p trans=virtio,version=9p2000.L,rw,_netdev,nofail,auto 0 0" | sudo tee -a /etc/fstab >/dev/null
  fi
  sudo systemctl daemon-reload
  sudo mount /mnt/utm || sudo mount -a
  mountpoint -q /mnt/utm
'
```

#### 8.3. Test Normal-User Read/Write (Without `sudo`)

Generate a unique temporary filename `PROBE=".ac_setup_probe_$(date +%s)_$$.tmp"`:
```bash
PROBE=".ac_setup_probe_$(date +%s)_$$.tmp"
DIRECT_WRITE_OK=0
if ssh -o BatchMode=yes "${SSH_ALIAS}" "echo guest-write-ok > '/mnt/utm/${PROBE}' && cat '/mnt/utm/${PROBE}' && rm -f '/mnt/utm/${PROBE}'"; then
  DIRECT_WRITE_OK=1
fi
```

#### 8.4. Documented `bindfs` Fallback (If Direct 9p Blocks Normal-User Writes)

Do **not** assume `uid=1000,gid=1000` works on Linux 9p (the `9p2000.L` protocol ignores `uid=`/`gid=` mount options for ownership mapping on many kernels). Do **not** use `chmod 777` or `chown -R` over student files.

If `DIRECT_WRITE_OK` is `0`:
1. Install `bindfs` (`sudo apt-get update && sudo apt-get install -y bindfs`).
2. Inspect actual UID/GID of the guest user (`id -u`, `id -g`) and the raw 9p mount (`stat -c '%u %g' /mnt/utm`).
3. Unmount `/mnt/utm`, create `/mnt/utm-raw` (`chmod 0555` while unmounted), ensure `/etc/fuse.conf` has `user_allow_other` uncommented, and configure `/etc/fstab` with explicit systemd mount ordering:

```fstab
# Raw UTM VirtFS/9p share
share /mnt/utm-raw 9p trans=virtio,version=9p2000.L,rw,_netdev,nofail,auto 0 0
# Permission-mapped workspace for ordinary student account
/mnt/utm-raw /mnt/utm fuse.bindfs map=<RAW_UID>/<GUEST_UID>:@<RAW_GID>/@<GUEST_GID>,allow_other,nofail,x-systemd.requires-mounts-for=/mnt/utm-raw 0 0
```
*(Replace `<RAW_UID>`, `<RAW_GID>`, `<GUEST_UID>`, `<GUEST_GID>` with the actual detected numeric IDs. Remove the earlier direct `share /mnt/utm 9p ...` line before adding these two lines so there are no duplicate entries.)*

4. Reload systemd and mount both:
```bash
sudo systemctl daemon-reload
sudo mount /mnt/utm-raw
sudo mount /mnt/utm
```

#### 8.5. Mandatory 9-Point Shared Workspace Verification

Execute **all** checks (using uniquely named probe files and removing **only** those probe files afterward):
1. `findmnt -T /mnt/utm` confirms `9p` (direct) or `fuse.bindfs` backed by `9p` at `/mnt/utm-raw`.
2. **Guest -> Host:** Create `guest_probe` from Ubuntu as the ordinary student user (no `sudo`) -> verify it exists on macOS at `"${SHARED_DIR}/${GUEST_PROBE}"` with matching content.
3. **Host -> Guest:** Create `host_probe` on macOS at `"${SHARED_DIR}/${HOST_PROBE}"` -> verify it is visible and readable inside Ubuntu at `/mnt/utm/${HOST_PROBE}`.
4. **Modify & Delete:** Append to `host_probe` from Ubuntu without `sudo`, verify updated content on macOS, then delete both temporary probe files.
5. **Existing files preserved:** Confirm pre-existing file count/listing in `"${SHARED_DIR}"` is untouched.
6. *(Check #8: Post-reboot persistence is verified in `REBOOT_VERIFIED`; Check #9: Assembly compile & execute in `/mnt/utm` is verified in `TOOLCHAIN_VERIFIED`.)*

- **Success criteria:** All workspace checks pass without `sudo` and without `chmod 777` / `chown -R`.
- **Failure conditions:** `/mnt/utm` not mounted, host/guest mismatch, normal user cannot write/modify/delete, or `noexec` blocks execution without resolution.
- **Recovery instructions:** Check UTM `directory share mode` (`VirtFS`) and `registry` (`update registry`), check `dmesg | grep -i 9p`, verify `fuse` and `user_allow_other` if using `bindfs`. Never declare the environment ready if `/mnt/utm` fails.

---

### Stage 9: `TOOLCHAIN_VERIFIED` (Assembly Toolchain & Course-Specific Files)

- **Preconditions:** `WORKSPACE_VERIFIED` passed.
- **Student approval required:** No (already approved in `PLAN_APPROVED`).
- **Exact operations:**

#### 9.1. Verify/Install Base Assembly Toolchain

```bash
ssh -o BatchMode=yes "${SSH_ALIAS}" '
  set -euo pipefail
  dpkg -s nasm gcc libc6-dev binutils >/dev/null 2>&1 || {
    sudo apt-get update
    sudo apt-get install -y nasm gcc libc6-dev binutils
  }
  uname -m
  dpkg --print-architecture
  nasm -v
  gcc --version | head -n 1
  ld --version | head -n 1
'
```

#### 9.2. Compile and Execute a Minimal x86_64 Assembly Program (Inside `/mnt/utm`)

Create a unique temporary assembly test inside `/mnt/utm` (verifying both the toolchain and execution from the shared workspace), then clean up only the test files:

```bash
ssh -o BatchMode=yes "${SSH_ALIAS}" '
  set -euo pipefail
  TDIR="/mnt/utm/.ac_asm_test_$$"
  mkdir -p "${TDIR}"
  trap "rm -rf \"${TDIR}\"" EXIT

  cat << "EOF" > "${TDIR}/hello.asm"
global _start
section .data
    msg db "AC-x86_64-OK", 10
    len equ $ - msg
section .text
_start:
    mov rax, 1
    mov rdi, 1
    mov rsi, msg
    mov rdx, len
    syscall
    mov rax, 60
    xor rdi, rdi
    syscall
EOF

  nasm -f elf64 "${TDIR}/hello.asm" -o "${TDIR}/hello.o"
  ld "${TDIR}/hello.o" -o "${TDIR}/hello"
  chmod +x "${TDIR}/hello"
  OUT="$("${TDIR}/hello")"
  test "${OUT}" = "AC-x86_64-OK"
  echo "ASM_EXEC_FROM_WORKSPACE=${OUT}"
'
```

> **If executing binaries directly on `/mnt/utm` fails due to `noexec` or 9p execute-bit limitations:**
> - Inspect `findmnt -no OPTIONS /mnt/utm` (check for `noexec`).
> - If `bindfs` is used, ensure `exec` is enabled (not `noexec`) and test again.
> - If the underlying macOS filesystem/9p layer prevents direct execution from `/mnt/utm`, clearly document this to the student in Hungarian and verify execution in `~/ac-bin` (or `/tmp`) as the documented build/run target while keeping source files in `/mnt/utm`.

#### 9.3. Course-Specific Files (`libio.a`, `io.inc`, `nlink`, `actest`)

- These university-specific files are **NOT** present in `Linux-x86-Dokumentacio-Mac`.
- **If the student supplied authorized local files during `USER_INPUT`:** Copy them via `scp` or into `"${SHARED_DIR}"` (or `/usr/local/bin` / `~/ac-tools` as instructed by the student), verify `file` shows `ELF 64-bit LSB ... x86-64`, and mark **Complete course-specific toolchain ready**.
- **If the student did not supply them:** Clearly record in the final report that the **Base Linux development environment is ready**, while the **course-specific tools (`libio.a`, `io.inc`, `nlink`, `actest`) still need to be obtained from the official university course portal / lab instructor**.

- **Success criteria:** `uname -m` == `x86_64`, `dpkg --print-architecture` == `amd64`, NASM + `ld` assemble/link 64-bit ELF, executable runs and prints `AC-x86_64-OK`.
- **Failure conditions:** Wrong architecture (`aarch64`), missing packages, assemble/link/exec error.
- **Recovery instructions:** Check `apt` sources/network, verify VM `architecture` is `x86_64`, re-run package install.

---

### Stage 10: `REBOOT_VERIFIED` (Full VM Reboot Persistence Check)

- **Preconditions:** `TOOLCHAIN_VERIFIED` passed.
- **Student approval required:** No.
- **Exact operations:** Perform a complete guest reboot and re-verify SSH, `/mnt/utm` persistence, bidirectional read/write, and assembly execution.

```bash
# Request clean guest reboot
ssh -o BatchMode=yes "${SSH_ALIAS}" 'sudo reboot' || true

# Wait for SSH to drop, then wait up to 5 minutes for it to return
sleep 10
for i in $(seq 1 60); do
  if ssh -o BatchMode=yes -o ConnectTimeout=5 "${SSH_ALIAS}" true 2>/dev/null; then
    break
  fi
  sleep 5
done

# Re-verify mount, normal-user write/read, and x86_64 architecture after reboot
REBOOT_PROBE=".ac_reboot_probe_$(date +%s)_$$.tmp"
ssh -o BatchMode=yes "${SSH_ALIAS}" "
  set -euo pipefail
  test \"\$(uname -m)\" = 'x86_64'
  mountpoint -q /mnt/utm
  echo 'reboot-ok' > '/mnt/utm/${REBOOT_PROBE}'
"
grep -qx 'reboot-ok' "${SHARED_DIR}/${REBOOT_PROBE}"
ssh -o BatchMode=yes "${SSH_ALIAS}" "rm -f '/mnt/utm/${REBOOT_PROBE}'"
```

- **Expected outputs:** VM reboots cleanly, SSH reconnects without prompts, `/mnt/utm` (and `/mnt/utm-raw` if using `bindfs`) is automatically mounted, and normal-user writes persist across macOS and Ubuntu.
- **Success criteria:** All post-reboot checks exit `0`.
- **Failure conditions:** VM hangs on reboot, SSH does not come back, or `/mnt/utm` is not mounted automatically.
- **Recovery instructions:** Check `/etc/fstab` syntax (`sudo findmnt --verify`), check `systemctl status mnt-utm.mount` and `journalctl -b -u mnt-utm.mount`, fix, and re-run `REBOOT_VERIFIED`.

---

### Stage 11: `COMPLETE` (Optional VS Code Integration, Cleanup, and Hungarian Handoff)

- **Preconditions:** `REBOOT_VERIFIED` passed.
- **Student approval required:** Only if VS Code displays a first-time trust or remote-platform confirmation dialog.

#### 11.1. Optional VS Code Remote - SSH Setup (Only If Approved)

```bash
CODE_BIN="$(command -v code || echo /Applications/Visual\ Studio\ Code.app/Contents/Resources/app/bin/code)"
if [ "${VSCODE_REQUESTED}" = "true" ] && [ -x "${CODE_BIN}" ]; then
  "${CODE_BIN}" --install-extension ms-vscode-remote.remote-ssh
  # Open the remote workspace at /mnt/utm using the verified SSH alias
  "${CODE_BIN}" --folder-uri "vscode-remote://ssh-remote+${SSH_ALIAS}/mnt/utm"
fi
```
- Never overwrite VS Code `settings.json` or unrelated extensions.
- Explain to the student in Hungarian that VS Code may ask to confirm the remote platform (**Linux**) and **Trust the authors of the files in this folder** on first open.
- **Failure of optional VS Code integration does NOT invalidate an otherwise verified terminal-based environment** — report the VS Code issue separately and still provide the CLI command.

#### 11.2. Safe Cleanup of Temporary Artifacts

Remove **only** temporary installation artifacts that are no longer needed:
- Temporary repository clone directory (`ac-docs.*`)
- Temporary working directory (`${WORK_DIR}`: `seed.iso`, `vmlinuz`, `initrd`, temporary `.applescript` files, downloaded `UTM.dmg`, downloaded ISO inside `${WORK_DIR}`)

**NEVER remove:**
- The installed UTM virtual machine or its virtual disk
- The student's shared directory or any files inside it
- `~/.ssh/id_ed25519_ac_server`, `~/.ssh/config`, or `~/.ssh/known_hosts`
- `${STATE_FILE}` (retained for safe future verification/repair/idempotency)

#### 11.3. Final Mandatory Acceptance Checklist

Before declaring success, verify every single item is **PASS**:

- [ ] UTM installed, signed, and operational
- [ ] VM uses QEMU backend with `x86_64` architecture
- [ ] Ubuntu Server 24.04 LTS (`amd64`) installed unattended
- [ ] VM boots cleanly from installed virtual disk (installer ISOs & temporary kernel args removed)
- [ ] Noninteractive SSH connection (`ssh -o BatchMode=yes ac-server true`) succeeds
- [ ] SSH port forwarding bound strictly to `127.0.0.1`
- [ ] Correct student Ubuntu account active
- [ ] `/mnt/utm` mounted via VirtFS/9p (or 9p + `bindfs`)
- [ ] Bidirectional file visibility verified between macOS and `/mnt/utm`
- [ ] Normal-user write/modify/delete access verified without `sudo`
- [ ] Mounting persists across a full VM reboot
- [ ] `nasm`, `gcc`, `libc6-dev`, and `binutils` installed and verified
- [ ] Minimal `x86_64` assembly program assembled, linked, and executed successfully
- [ ] Course-specific tools (`libio.a`, `io.inc`, `nlink`, `actest`) verified **or** explicitly reported as pending
- [ ] Optional VS Code Remote-SSH configured (if requested) **or** skipped
- [ ] Pre-existing student files preserved untouched

#### 11.4. Concise Hungarian Completion Report Template

Present the final summary to the student in Hungarian containing:
1. **Állapot:** Alap Linux + x86_64 Assembly fejlesztői környezet kész (és külön jelezve, ha a tantárgyi fájlok — `libio.a`, `io.inc`, `nlink`, `actest` — még hiányoznak).
2. **VM indítása:** `/Applications/UTM.app/Contents/MacOS/utmctl start "<VM_NAME>"` (vagy az UTM alkalmazásban a Play gomb).
3. **VM biztonságos leállítása:** `ssh <SSH_ALIAS> "sudo poweroff"` (vagy `/Applications/UTM.app/Contents/MacOS/utmctl stop "<VM_NAME>" --request`).
4. **SSH csatlakozás:** `ssh <SSH_ALIAS>`
5. **Megosztott munkakönyvtár:** Ubuntu-ban `/mnt/utm` $\leftrightarrow$ macOS-en `<SHARED_DIR>`.
6. **VS Code megnyitása (ha be lett állítva):** `code --folder-uri "vscode-remote://ssh-remote+<SSH_ALIAS>/mnt/utm"`
7. **Telepített eszközök listája** és **hiányzó opcionális / tantárgyi komponensek**.
8. **Hasznos hibaelhárító parancsok:**
   - VM állapot: `/Applications/UTM.app/Contents/MacOS/utmctl status "<VM_NAME>"`
   - SSH teszt: `ssh -v <SSH_ALIAS> true`
   - Mount ellenőrzés: `ssh <SSH_ALIAS> "findmnt -T /mnt/utm"`
   - Architektúra ellenőrzés: `ssh <SSH_ALIAS> "uname -m"`
