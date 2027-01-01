# AI-Assisted Automated Setup Manual: x86_64 Ubuntu Server on Apple Silicon Mac (UTM)

> **Audience:** Local terminal-capable AI coding agents (e.g., Codex CLI, Claude Code, Gemini CLI, or any local shell-capable agent) running on a student's Apple Silicon Mac.  
> **Student Communication Language:** **Hungarian (`hu`) by default**, unless the student explicitly asks for another language. Explain significant steps briefly so the student understands what is being installed without needing to know UTM, QEMU, Subiquity, SSH, or 9p internals.  
> **Course Context:** *Számítási rendszerek architektúrája* (Computer Systems Architecture), Babeș–Bolyai University — emulated `x86_64` (`amd64`) Ubuntu Server environment on Apple Silicon (`arm64`) macOS using UTM's QEMU backend.

---

## 1. Mission, Rules, and Policy

### 1.1. Goal

Provision, configure, and verify a reboot-persistent `x86_64` Ubuntu Server 24.04 LTS virtual machine in UTM on an Apple Silicon Mac, with:

- Localhost-only (`127.0.0.1`) SSH access configured under an SSH alias (`ac-server` by default) using SSH public-key authentication.
- A student-selected macOS folder shared via UTM VirtFS/9p and mounted inside Ubuntu at **`/mnt/utm`** with verified normal-user read/write access (using a `bindfs` fallback if UID/GID mismatch blocks normal-user writes).
- Verified `x86_64` assembly development toolchain (`nasm`, `gcc`, `libc6-dev`, `binutils`).
- Optional VS Code Remote-SSH integration if approved by the student.
- Clear distinction between **Base Linux development environment ready** and **Complete course-specific toolchain ready** (when university-restricted files `libio.a`, `io.inc`, `nlink`, and `actest` are supplied by the student).

### 1.2. Strict Terminal-Only Policy

All operations **MUST** use terminal commands or supported programmatic interfaces.

**Permitted:** POSIX/zsh/bash shell commands (BSD-safe on macOS), `osascript` using UTM's `UTM.sdef` AppleScript dictionary, `utmctl`, supported QEMU configuration via UTM, Ubuntu Subiquity Autoinstall + cloud-init `NoCloud`, OpenSSH, `qemu-guest-agent` via `utmctl exec`, supported package managers (`apt`, Homebrew if present/approved), supported application CLIs (`code`, `hdiutil`, `codesign`, `spctl`), and temporary locally generated scripts.

**Prohibited:** Screenshot-driven computer use, simulated mouse clicks (`input mouse click` / Accessibility), GUI scripting via `System Events`, simulated keyboard navigation through installer screens (`input keystroke` / `input scan code`), browser-based UI automation, or bypassing macOS Gatekeeper / TCC / Automation / `sudo` prompts.

**Stop-and-explain rule:** If macOS displays a security or Automation dialog, explain it in Hungarian and wait for the student to approve it. If an essential step cannot be performed programmatically on the student's macOS/UTM version, stop at that step, explain the minimum manual action, wait for confirmation, and re-verify programmatically.

### 1.3. Safety and Privacy Guardrails

- **Never** read private SSH keys (`~/.ssh/id_*` without `.pub`), unrelated personal files, keychains, or credentials.
- **Never** ask the student to paste passwords or private keys into the AI conversation.
- **Never** grant permanent passwordless root (`NOPASSWD:ALL`) to the student account. Use `utmctl exec` (via `qemu-guest-agent`) for root-level provisioning during setup.
- **Never** modify or delete unrelated existing UTM VMs; always address the managed VM by its **UUID**.
- **Never** overwrite existing student coursework, existing SSH private keys, or unrelated `~/.ssh/config` entries.
- **Never** share `~`, `/`, `/Users`, `/Applications`, or `/System` by default.
- **Never** use `chmod 777` or `chown -R` over student files.
- **Never** fabricate or download unknown binaries for `libio.a`, `io.inc`, `nlink`, or `actest`, and never solve laboratory assignments.
- **Never** declare the environment ready if any mandatory acceptance criterion fails.

---

## 2. Authoritative Sources and Verification Matrix

### 2.1. Official References

| Component | Official Source | Compatibility / Version Basis |
| --- | --- | --- |
| UTM Documentation & Scripting | https://docs.getutm.app/ and https://docs.getutm.app/scripting/scripting/ | UTM 4.5+ (locally inspected: UTM 4.7.5, build 118) |
| UTM Upstream Source & Releases | https://github.com/utmapp/UTM (`Scripting/UTMScriptingConfigImpl.swift`, `Configuration/UTMQemuConfiguration+Arguments.swift`, `utmctl/UTMCtl.swift`) | `UTM.sdef` bundled at `/Applications/UTM.app/Contents/Resources/UTM.sdef` |
| Ubuntu Server 24.04 LTS Releases | https://releases.ubuntu.com/24.04/ and https://ubuntu.com/download/server | Pinned: `ubuntu-24.04.5-live-server-amd64.iso` |
| Subiquity Autoinstall Reference | https://canonical-subiquity.readthedocs-hosted.com/ | Autoinstall `version: 1`, `identity`, `ssh`, `storage`, `shutdown: poweroff` |
| cloud-init NoCloud Datasource | https://cloudinit.readthedocs.io/ | `CIDATA` volume label with `user-data` and `meta-data` |
| QEMU Documentation | https://www.qemu.org/docs/ | `qemu-system-x86_64`, `q35`, `virtio-9p-pci`, `-kernel`/`-initrd`/`-append` |
| `bindfs` Documentation | https://bindfs.org/ | `fuse.bindfs` with `map=`, `allow_other`, `x-systemd.requires-mounts-for=` |
| VS Code Remote - SSH | https://code.visualstudio.com/docs/remote/ssh | `code --install-extension ms-vscode-remote.remote-ssh`, `code --folder-uri` |
| OpenSSH & macOS CLI | https://man.openbsd.org/ssh_config, `man hdiutil`, `man codesign`, `man spctl`, `man osascript` | Native macOS BSD tools (`shasum -a 256`, `hdiutil makehybrid`, `ruby -ryaml`, `lsof`, `nc`) |

### 2.2. Verification Matrix (Verified vs. Syntax-Only vs. Runtime-Untested)

| Mechanism | Status | Evidence / Caveat |
| --- | --- | --- |
| UTM `UTM.sdef` properties, `UTMScriptingConfigImpl.swift`, `UTMQemuConfiguration+Arguments.swift`, `UTMCtl.swift` | **Verified locally & upstream** | Inspected UTM 4.7.5 `UTM.sdef` + upstream Swift source. Confirmed `parsedUserArguments` splits unquoted whitespace (so multi-word `-append` and paths **must** be double-quoted inside `argument string`) and `utmctl exec` accepts `--input --cmd <bin> <args...>`. |
| `sdef /Applications/UTM.app` failing without full Xcode | **Verified locally** | macOS Command Line Tools lacks full `sdef`; always read `/Applications/UTM.app/Contents/Resources/UTM.sdef` directly. |
| UTM signature verification (`codesign`, `spctl`) | **Verified locally** | Confirmed `Notarized Developer ID` on `/Applications/UTM.app`. |
| Ubuntu 24.04.5 LTS `SHA256SUMS` & GPG key `D94AA3F0EFE21092` | **Live-verified** | `ubuntu-24.04.5-live-server-amd64.iso` SHA-256: `97f3d7ffb032c3eb3b23d2c8be9cc76e60c2c1f2c0146ba5ba9fe01cafae0fd8`. |
| Password provisioning (`identity.password: "!"` locked default or established `openssl@3` / `mkpasswd`) | **Verified locally** | Avoids custom crypto and macOS LibreSSL `-6` / Python `crypt` limitations; SSH uses public-key auth and root setup uses `utmctl exec` (zero `NOPASSWD:ALL`). |
| AppleScript & Bash & YAML syntax (`osacompile`, `bash -n`, `ruby -ryaml`) | **Syntax-validated** | Compiles cleanly against UTM 4.7.5; not yet executed end-to-end on a live VM. |
| Live QEMU direct-kernel boot (`uefi:true` + `file urls` + `casper` CD-ROM + `CIDATA`) | **Runtime-untested** | Documented in UTM Swift source and Ubuntu Subiquity; must be verified in a controlled real-machine test. |
| Live Subiquity Autoinstall → `shutdown: poweroff` → disk boot → `utmctl exec` → 9p/`bindfs` reboot persistence | **Runtime-untested** | Requires controlled real-machine testing on Apple Silicon. |

---

## 3. State Machine Overview and Persistent State

Execute the 11 stages strictly in order. Do **not** advance until the current stage's verification commands pass.

```
DISCOVERY -> USER_INPUT -> PLAN_APPROVED -> HOST_PREPARED -> VM_CREATED
  -> UBUNTU_INSTALLED -> SSH_VERIFIED -> WORKSPACE_VERIFIED
  -> TOOLCHAIN_VERIFIED -> REBOOT_VERIFIED -> COMPLETE
```

### 3.1. Persistent State & Command Timeout Helpers (Per-Installation, Atomic, Stale-Lock Safe)

Each installation uses a unique state file `${STATE_DIR}/install-${INSTALL_ID}.json` (created only **after** `PLAN_APPROVED`; never store passwords or private keys). Source these helpers once `PLAN_APPROVED` passes and call `save_state` **only after** every verification assertion in a stage passes:

```bash
STATE_DIR="${HOME}/.local/state/ac-linux-setup"
LOG_DIR="${STATE_DIR}/logs"
INSTALL_ID="${INSTALL_ID:-$(uuidgen | tr '[:upper:]' '[:lower:]')}"
STATE_FILE="${STATE_DIR}/install-${INSTALL_ID}.json"

# Portable macOS command-level timeout helper (GNU timeout is not native on macOS).
# Terminates the local process group with SIGTERM -> SIGKILL and returns 124 on timeout.
# IMPORTANT: Exit 124 cancels only the local CLI client, NOT an in-flight UTM or guest operation.
# Before retrying any mutating command after exit 124, reconcile actual live state first
# (e.g., utmctl list/status, findmnt, /etc/fstab, dpkg -s).
run_with_timeout() {
  local secs="$1"
  shift
  /usr/bin/perl -e '
    my $t = shift @ARGV;
    my $pid = fork();
    die "fork failed: $!" unless defined $pid;
    if ($pid == 0) {
      setpgrp(0, 0);
      exec @ARGV or exit 127;
    }
    local $SIG{ALRM} = sub {
      kill "TERM", -$pid;
      select(undef, undef, undef, 1);
      kill "KILL", -$pid;
      waitpid($pid, 0);
      exit 124;
    };
    alarm $t;
    waitpid($pid, 0);
    alarm 0;
    exit(($? & 127) ? (128 + ($? & 127)) : ($? >> 8));
  ' "${secs}" "$@"
}

save_state() {
  set -euo pipefail
  local stage="$1"
  shift
  mkdir -p "${STATE_DIR}" "${LOG_DIR}"
  chmod 700 "${STATE_DIR}"

  # Concurrency protection via atomic mkdir lock + safe stale-lock recovery
  local lock_dir="${STATE_DIR}/.lock"
  local locked=0
  for _ in $(seq 1 50); do
    if mkdir "${lock_dir}" 2>/dev/null; then
      # Atomically publish owner metadata so readers never observe partial content
      printf '%s %s\n' "$$" "$(date +%s)" > "${lock_dir}/.owner.$$"
      mv -f "${lock_dir}/.owner.$$" "${lock_dir}/owner"
      locked=1
      break
    fi
    if [ -d "${lock_dir}" ]; then
      local owner_pid="" owner_ts="" now_ts dir_mtime="" stale_detected=0
      now_ts="$(date +%s)"
      if [ -f "${lock_dir}/owner" ]; then
        read -r owner_pid owner_ts < "${lock_dir}/owner" 2>/dev/null || true
        if [ -n "${owner_pid}" ] && [[ "${owner_pid}" =~ ^[0-9]+$ ]] && ! kill -0 "${owner_pid}" 2>/dev/null; then
          stale_detected=1
        elif [ -n "${owner_ts}" ] && [[ "${owner_ts}" =~ ^[0-9]+$ ]] && [ $((now_ts - owner_ts)) -gt 60 ] && { [ -z "${owner_pid}" ] || ! kill -0 "${owner_pid}" 2>/dev/null; }; then
          stale_detected=1
        fi
      else
        # Handle process killed between mkdir and owner-file creation (grace period: 15s)
        dir_mtime="$(stat -f %m "${lock_dir}" 2>/dev/null || echo "${now_ts}")"
        if [ $((now_ts - dir_mtime)) -gt 15 ]; then
          stale_detected=1
        fi
      fi
      if [ "${stale_detected}" -eq 1 ]; then
        # Atomic mv ensures only one concurrent recoverer wins and cleans up the stale lock
        local stale="${STATE_DIR}/.lock.stale.$$.$RANDOM"
        if mv "${lock_dir}" "${stale}" 2>/dev/null; then
          rm -rf "${stale}" 2>/dev/null || true
        fi
        continue
      fi
    fi
    sleep 0.2
  done
  if [ "${locked}" -ne 1 ]; then
    echo "ERROR: Could not acquire state lock ${lock_dir} (held by live process)" >&2
    return 1
  fi
  # Release lock ONLY if we still own it
  trap '
    if [ -f "${lock_dir}/owner" ]; then
      read -r _own_pid _ < "${lock_dir}/owner" 2>/dev/null || true
      [ "${_own_pid:-}" = "$$" ] && rm -rf "${lock_dir}" 2>/dev/null || true
    fi
  ' RETURN

  # Deterministic temp file (never glob stale temp files)
  local tmp_file
  tmp_file="$(mktemp "${STATE_FILE}.tmp.XXXXXX")"
  chmod 600 "${tmp_file}"

  /usr/bin/ruby -rjson -rtime -e '
    state_path, tmp_path, stage, install_id = ARGV[0], ARGV[1], ARGV[2], ARGV[3]
    data = {}
    if File.exist?(state_path)
      begin
        data = JSON.parse(File.read(state_path))
        raise JSON::ParserError, "root is not an object" unless data.is_a?(Hash)
      rescue JSON::ParserError => e
        backup = "#{state_path}.corrupt.#{Time.now.utc.strftime("%Y%m%dT%H%M%SZ")}"
        File.rename(state_path, backup)
        abort "ERROR: Corrupt state file backed up to #{backup}: #{e.message}"
      end
    end
    data["install_id"] = install_id
    data["current_stage"] = stage
    data["updated_at"] = Time.now.utc.iso8601
    ARGV[4..].each do |kv|
      k, v = kv.split("=", 2)
      data[k] = v if k && !k.empty?
    end
    File.open(tmp_path, "w", 0600) do |f|
      f.write(JSON.pretty_generate(data) + "\n")
      f.fsync
    end
  ' "${STATE_FILE}" "${tmp_file}" "${stage}" "${INSTALL_ID}" "$@" || {
    rm -f "${tmp_file}"
    return 1
  }

  mv -f "${tmp_file}" "${STATE_FILE}"
}
```

### 3.2. Re-Run, Idempotency, and Rollback Policy

If `${STATE_FILE}` exists, or an existing UTM VM named `AC-Linux-Server` (or `Host ac-server` in `~/.ssh/config`) is detected during `DISCOVERY`:
1. Inspect live state (`utmctl status`, SSH test, `/mnt/utm` mount, toolchain).
2. Present findings in Hungarian and offer: **(a) Verify/Repair** (resume from first failing stage), **(b) Reuse** existing VM, or **(c) Create a separate VM** with a distinct name and port.
3. **Never** create duplicate VMs, reinstall over an existing VM, or delete a failed VM without explicit student approval.
4. On student-requested rollback, reverse **only** host changes recorded in `${STATE_FILE}` (e.g., restore timestamped `~/.ssh/config` / `~/.ssh/known_hosts` backups) and remove only temporary files in `${WORK_DIR}`. Never delete pre-existing student files or SSH keys.

---

## 4. Stage-by-Stage Specification

---

### Stage 1: `DISCOVERY` (Mandatory Read-Only Preflight)

- **Preconditions:** The AI has cloned/downloaded this repository into a unique temp directory (`mktemp -d "${TMPDIR:-/tmp}/ac-docs.XXXXXX"`) and read both `AI_SETUP.md` and `README.md`.
- **Student approval required:** No (strictly read-only).
- **Exact operations:**

```bash
echo "=== SYSTEM ==="
uname -m
sw_vers
sysctl -n hw.ncpu
sysctl -n hw.memsize
vm_stat | head -n 10
df -h "$HOME"
id -un
printf 'HOME=%s\n' "$HOME"

echo "=== UTM ==="
if [ -d "/Applications/UTM.app" ]; then
  defaults read /Applications/UTM.app/Contents/Info.plist CFBundleShortVersionString 2>/dev/null || true
  defaults read /Applications/UTM.app/Contents/Info.plist CFBundleVersion 2>/dev/null || true
  [ -x "/Applications/UTM.app/Contents/MacOS/utmctl" ] && echo "utmctl=present"
  [ -f "/Applications/UTM.app/Contents/Resources/UTM.sdef" ] && echo "utm_sdef=present"
  grep -E 'name="(update registry|qemu additional arguments|port forwards|directory share mode)"' \
    /Applications/UTM.app/Contents/Resources/UTM.sdef 2>/dev/null || true
  /Applications/UTM.app/Contents/MacOS/utmctl list 2>&1 || true
else
  echo "utm=not_installed"
fi

echo "=== ISOS ==="
find "$HOME/Downloads" "$HOME/Documents" -maxdepth 2 -iname "*ubuntu*24.04*amd64*.iso" 2>/dev/null || true

echo "=== TOOLS ==="
for tool in curl shasum hdiutil osascript osacompile ssh ssh-keygen ssh-keyscan lsof nc ruby python3 git brew gpg code; do
  if command -v "$tool" >/dev/null 2>&1; then
    printf '%s=%s\n' "$tool" "$(command -v "$tool")"
  else
    printf '%s=missing\n' "$tool"
  fi
done
[ -x "/Applications/Visual Studio Code.app/Contents/Resources/app/bin/code" ] && echo "vscode_app_cli=present"

echo "=== SSH (PUBLIC KEYS & ALIASES ONLY) ==="
ls -la "$HOME/.ssh"/*.pub 2>/dev/null || echo "no_public_keys"
[ -f "$HOME/.ssh/config" ] && grep -iE '^[[:space:]]*Host[[:space:]]+' "$HOME/.ssh/config" 2>/dev/null || true

echo "=== PORTS ==="
for p in 2222 2223 2224 2225; do
  if lsof -nP -iTCP:"$p" -sTCP:LISTEN >/dev/null 2>&1; then
    echo "port_${p}=in_use"
  else
    echo "port_${p}=free"
  fi
done

echo "=== COURSE DIRS & STATE ==="
for d in "$HOME/Documents/AC-Labor" "$HOME/Documents/Ubuntu-server"; do
  [ -d "$d" ] && printf 'dir_exists=%s\n' "$d"
done
[ -f "$HOME/.local/state/ac-linux-setup/state.json" ] && cat "$HOME/.local/state/ac-linux-setup/state.json" || echo "previous_state=none"
```

- **Resource Auto-Sizing:**
  - Host RAM 8 GiB → VM RAM `3072` MiB, CPU `min(4, hw.ncpu / 2)` (at least 2), Disk `65536` MiB (64 GiB dynamic qcow2).
  - Host RAM 16 GiB → VM RAM `4096` MiB, CPU `4`, Disk `65536` MiB.
  - Host RAM 24 GiB+ → VM RAM `4096`–`6144` MiB, CPU `4`, Disk `65536` MiB.
- **Verification & Success criteria:** `uname -m` is `arm64`, free disk on `$HOME` ≥ 20 GiB, all preflight items recorded without modifying host files.
- **Failure / Recovery:** If `arm64` is false (Intel Mac) or disk < 15 GiB, explain in Hungarian and stop before proceeding.

---

### Stage 2: `USER_INPUT` (Mandatory Student Questionnaire)

- **Preconditions:** `DISCOVERY` passed.
- **Student approval required:** Yes.
- **Exact operations:** Ask all required questions in **one grouped Hungarian message** with a beginner one-word option (*"Válaszolj egyszerűen: **alapértelmezett** / **OK**, ha az ajánlott értékeket elfogadod"*):
  1. **Megosztott macOS mappa:** Default `~/Documents/AC-Labor` (or existing `~/Documents/Ubuntu-server` if found). Refuse `~`, `/`, `/Users`, `/Applications`, `/System`.
  2. **Ubuntu felhasználónév:** Lowercase POSIX name (`^[a-z_][a-z0-9_-]{0,31}$`), e.g. sanitized `id -un`.
  3. **VM név:** Default `AC-Linux-Server` (if taken, offer repair/reuse or `AC-Linux-Server-2`).
  4. **Memória, CPU, lemezméret:** Present auto-sized defaults.
  5. **VS Code Remote - SSH integráció:** Default `Igen` if VS Code is installed, `Nem` otherwise.
  6. **Tantárgyi eszközök (`libio.a`, `io.inc`, `nlink`, `actest`):** Note they are not in this repository; ask if the student already has authorized local copies and their path.
  7. **SSH kulcs:** Dedicated `~/.ssh/id_ed25519_ac_server` (recommended) or approved existing `.pub` key.

**Safe path normalization (supports spaces, Unicode, Hungarian accents):**
```bash
normalize_shared_dir() {
  local raw="$1"
  raw="${raw/#\~/$HOME}"
  local parent base
  parent="$(dirname "$raw")"
  base="$(basename "$raw")"
  if [ -d "$raw" ]; then
    (cd "$raw" && pwd -P)
  elif [ -d "$parent" ]; then
    printf '%s/%s\n' "$(cd "$parent" && pwd -P)" "$base"
  else
    printf '%s\n' "$raw"
  fi
}
```
Validate: `SHARED_DIR` must not equal `"$HOME"`, `"/"`, `"/Users"`, `"/Applications"`, or `"/System"`; `GUEST_USER` must match `^[a-z_][a-z0-9_-]{0,31}$`.

- **Success criteria:** All required choices collected and validated.
- **Failure / Recovery:** Explain any invalid field in Hungarian and re-ask only that field.

---

### Stage 3: `PLAN_APPROVED` (Installation Plan & Explicit Approval Gate)

- **Preconditions:** `USER_INPUT` passed.
- **Student approval required:** **YES (MANDATORY GATE).**
- **Exact operations:** Present a concise Hungarian plan covering all 14 items:
  1. Ubuntu version (`Ubuntu Server 24.04.5 LTS amd64`)
  2. UTM reuse vs. install decision
  3. VM name and UTM storage location (`~/Library/Containers/com.utmapp.UTM/Data/Documents/`)
  4. Architecture (`x86_64`) and backend (`QEMU`, `machine: q35`, `hypervisor: false`, `uefi: true`)
  5. RAM, CPU cores, and 64 GiB dynamic qcow2 disk
  6. Normalized macOS shared directory path
  7. Guest mount point (`/mnt/utm`, VirtFS/9p tag `share`, `bindfs` fallback if needed)
  8. Ubuntu username and hostname (`ac-server`)
  9. Auth method: SSH public-key login (`allow-pw: false`) + local Linux password hash set interactively via terminal (never shared in chat; no permanent `NOPASSWD:ALL`)
  10. Localhost-only SSH forwarding (`127.0.0.1:<port>` → `:22`) and SSH alias (`ac-server`)
  11. Packages/apps to install (guest: `openssh-server`, `qemu-guest-agent`, `nasm`, `gcc`, `libc6-dev`, `binutils`, `bindfs` if needed; host: UTM if missing, VS Code Remote-SSH if approved)
  12. Existing files to modify (`~/.ssh/config`, `~/.ssh/known_hosts` — both backed up first — and `~/.local/state/ac-linux-setup/state.json`)
  13. Downloads & storage (~3.1 GB ISO, ~400 MB UTM DMG if needed, ~4–6 GB initial disk growing up to 64 GiB)
  14. Known limitations & manual approvals (macOS Automation/Gatekeeper prompts, interactive password prompt on `/dev/tty`, 10–25 min emulated install time, missing course-specific files if not supplied).
- **Success criteria:** Explicit student approval. Any later material deviation requires re-approval.

---

### Stage 4: `HOST_PREPARED` (UTM, ISO, Checksums, SSH Key, Password Hash, and Seed ISO)

- **Preconditions:** `PLAN_APPROVED` passed.
- **Student approval required:** Only for macOS Gatekeeper/admin prompts (if installing UTM) and the interactive `/dev/tty` Ubuntu password prompt.
- **Exact operations:**

#### 4.1. Initialize Workspace, Shared Directory, and State

```bash
WORK_DIR="$(mktemp -d "${TMPDIR:-/tmp}/ac-setup.XXXXXX")"
chmod 700 "${WORK_DIR}"
mkdir -p "${SHARED_DIR}"
```

#### 4.2. Install (If Needed) and Verify UTM

If `/Applications/UTM.app` is missing, install via `brew install --cask utm` (if Homebrew is present) or native macOS DMG download:
```bash
if [ ! -d "/Applications/UTM.app" ]; then
  if command -v brew >/dev/null 2>&1; then
    brew install --cask utm
  else
    curl -fL --retry 3 --retry-delay 5 -o "${WORK_DIR}/UTM.dmg" \
      "https://github.com/utmapp/UTM/releases/latest/download/UTM.dmg"
    UTM_MNT="${WORK_DIR}/utm-dmg"
    mkdir -p "${UTM_MNT}"
    hdiutil attach -readonly -nobrowse -mountpoint "${UTM_MNT}" "${WORK_DIR}/UTM.dmg"
    cp -R "${UTM_MNT}/UTM.app" /Applications/UTM.app
    hdiutil detach "${UTM_MNT}"
  fi
fi

codesign --verify --deep --strict /Applications/UTM.app
spctl --assess --type execute /Applications/UTM.app

UTM_SDEF="/Applications/UTM.app/Contents/Resources/UTM.sdef"
test -f "${UTM_SDEF}"
grep -q 'name="directory share mode"' "${UTM_SDEF}"
grep -q 'name="port forwards"' "${UTM_SDEF}"
grep -q 'name="update registry"' "${UTM_SDEF}"
grep -q 'name="qemu additional arguments"' "${UTM_SDEF}"
```
*(If an older UTM < 4.5 lacks these properties, ask the student to approve upgrading UTM rather than editing `config.plist`.)*

#### 4.3. Download and Verify Ubuntu Server 24.04.5 LTS (`amd64`) ISO

```bash
ISO_DIR="${WORK_DIR}/iso"
mkdir -p "${ISO_DIR}"
UBUNTU_BASE="https://releases.ubuntu.com/24.04"
ISO_NAME="ubuntu-24.04.5-live-server-amd64.iso"

curl -fsSL --connect-timeout 15 --max-time 60 -o "${ISO_DIR}/SHA256SUMS" "${UBUNTU_BASE}/SHA256SUMS"
curl -fsSL --connect-timeout 15 --max-time 60 -o "${ISO_DIR}/SHA256SUMS.gpg" "${UBUNTU_BASE}/SHA256SUMS.gpg"

if command -v gpg >/dev/null 2>&1; then
  GNUPGHOME="${WORK_DIR}/gnupg"
  mkdir -p "${GNUPGHOME}" && chmod 700 "${GNUPGHOME}"
  export GNUPGHOME
  gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys D94AA3F0EFE21092 || true
  gpg --batch --verify "${ISO_DIR}/SHA256SUMS.gpg" "${ISO_DIR}/SHA256SUMS"
fi

if [ -z "${ISO_PATH:-}" ] || [ ! -f "${ISO_PATH}" ]; then
  ISO_PATH="${ISO_DIR}/${ISO_NAME}"
  curl -fL --connect-timeout 15 --max-time 1800 --retry 3 --retry-delay 5 -C - -o "${ISO_PATH}" "${UBUNTU_BASE}/${ISO_NAME}"
fi

EXPECTED_SHA="$(awk -v f="*${ISO_NAME}" '$2 == f { print $1 }' "${ISO_DIR}/SHA256SUMS")"
ACTUAL_SHA="$(shasum -a 256 "${ISO_PATH}" | awk '{ print $1 }')"
test -n "${EXPECTED_SHA}" && test "${EXPECTED_SHA}" = "${ACTUAL_SHA}"
```

#### 4.4. Prepare Dedicated SSH Key (Never Overwrite Existing Keys)

```bash
mkdir -p "${HOME}/.ssh" && chmod 700 "${HOME}/.ssh"
SSH_KEY_PATH="${SSH_KEY_PATH:-${HOME}/.ssh/id_ed25519_ac_server}"
if [ ! -f "${SSH_KEY_PATH}" ]; then
  ssh-keygen -t ed25519 -N "" \
    -C "ac-server-$(id -un)@$(scutil --get LocalHostName 2>/dev/null || hostname -s)" \
    -f "${SSH_KEY_PATH}"
fi
chmod 600 "${SSH_KEY_PATH}"
chmod 644 "${SSH_KEY_PATH}.pub"
```

#### 4.5. Password Provisioning (Established Tools or Locked Default — Zero Custom Crypto)

macOS `/usr/bin/openssl` (LibreSSL) does not support `openssl passwd -6`, and Python 3.13+ removed `crypt`. Avoid hand-rolled cryptography:
- **If an established hash generator is already installed** (Homebrew `openssl@3` or `mkpasswd`), optionally prompt the student interactively on `/dev/tty` into a `0600` temp file (`${PW_HASH_FILE}`).
- **Default (zero extra dependencies):** Set `identity.password: "!"` (standard `shadow(5)` locked password). SSH uses public-key authentication (`allow-pw: false`), setup uses `utmctl exec` for root tasks (zero `NOPASSWD:ALL`), and the student can set a local `sudo`/console password afterward using Ubuntu's native `passwd`.

```bash
set -euo pipefail
PW_HASH_FILE="${WORK_DIR}/pw.hash"
rm -f "${PW_HASH_FILE}"
(umask 077; touch "${PW_HASH_FILE}")

if command -v brew >/dev/null 2>&1 && [ -x "$(brew --prefix openssl@3 2>/dev/null)/bin/openssl" ]; then
  "$(brew --prefix openssl@3)/bin/openssl" passwd -6 < /dev/tty > "${PW_HASH_FILE}"
  grep -q '^\$6\$' "${PW_HASH_FILE}"
elif command -v mkpasswd >/dev/null 2>&1; then
  mkpasswd --method=SHA-512 < /dev/tty > "${PW_HASH_FILE}"
  grep -q '^\$6\$' "${PW_HASH_FILE}"
else
  printf '!\n' > "${PW_HASH_FILE}"
fi
```

#### 4.6. Extract Kernel/Initrd, Generate & Validate Subiquity `user-data`, and Build `CIDATA` Seed ISO

```bash
set -euo pipefail
ISO_MNT="${WORK_DIR}/ubuntu-iso-mnt"
BOOT_DIR="${WORK_DIR}/boot"
SEED_DIR="${WORK_DIR}/seed"
mkdir -p "${ISO_MNT}" "${BOOT_DIR}" "${SEED_DIR}"

hdiutil attach -readonly -nobrowse -mountpoint "${ISO_MNT}" "${ISO_PATH}"
cp "${ISO_MNT}/casper/vmlinuz" "${BOOT_DIR}/vmlinuz"
cp "${ISO_MNT}/casper/initrd" "${BOOT_DIR}/initrd"
hdiutil detach "${ISO_MNT}"
test -s "${BOOT_DIR}/vmlinuz" && test -s "${BOOT_DIR}/initrd"

# Write meta-data and user-data safely without sed delimiter hazards
cat > "${SEED_DIR}/meta-data" <<EOF
instance-id: ac-linux-${INSTALL_ID}
local-hostname: ${GUEST_HOSTNAME}
EOF

SSH_PUBKEY="$(cat "${SSH_KEY_PATH}.pub")"
PW_HASH="$(cat "${PW_HASH_FILE}")"

cat > "${SEED_DIR}/user-data" <<EOF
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
  identity:
    hostname: "${GUEST_HOSTNAME}"
    realname: "${GUEST_USER}"
    username: "${GUEST_USER}"
    password: '${PW_HASH}'
  ssh:
    install-server: true
    allow-pw: false
    authorized-keys:
      - "${SSH_PUBKEY}"
  packages:
    - openssh-server
    - qemu-guest-agent
    - nasm
    - gcc
    - libc6-dev
    - binutils
  late-commands:
    - curtin in-target --target=/target -- systemctl enable ssh qemu-guest-agent
    - curtin in-target --target=/target -- mkdir -p /mnt/utm
    - curtin in-target --target=/target -- chmod 0555 /mnt/utm
    - curtin in-target --target=/target -- /bin/sh -c "printf '%s\n' '${INSTALL_ID}' > /etc/ac-setup-install-id && chmod 0644 /etc/ac-setup-install-id"
  shutdown: poweroff
EOF
chmod 600 "${SEED_DIR}/user-data"
rm -f "${PW_HASH_FILE}"

# Validate user-data against the official Subiquity autoinstall JSON schema (plus YAML/structural checks)
SCHEMA_FILE="${WORK_DIR}/autoinstall-schema.json"
curl -fsSL --connect-timeout 15 --max-time 30 -o "${SCHEMA_FILE}" \
  "https://raw.githubusercontent.com/canonical/subiquity/main/autoinstall-schema.json"

/usr/bin/ruby -ryaml -rjson -e '
  raw = File.read(ARGV[0])
  raise "Missing #cloud-config header" unless raw.lines.first.to_s.strip == "#cloud-config"
  doc = YAML.safe_load(raw)
  ai = doc["autoinstall"] || raise("Missing autoinstall block")
  schema = JSON.parse(File.read(ARGV[1]))
  props = schema["properties"] || {}
  ai.each_key { |k| raise "Key #{k} not defined in Subiquity autoinstall-schema.json" unless props.key?(k) }
  raise "Invalid version" unless ai["version"] == 1
  pw = ai.dig("identity", "password").to_s
  raise "Invalid identity password" unless pw == "!" || pw.start_with?("$6$")
  raise "Missing ssh authorized-keys" if Array(ai.dig("ssh", "authorized-keys")).empty?
  shutdown_enum = schema.dig("properties", "shutdown", "enum") || ["reboot", "poweroff"]
  raise "Invalid shutdown value" unless shutdown_enum.include?(ai["shutdown"])
' "${SEED_DIR}/user-data" "${SCHEMA_FILE}"

SEED_ISO="${WORK_DIR}/seed.iso"
hdiutil makehybrid -o "${SEED_ISO}" -iso -joliet -default-volume-name CIDATA "${SEED_DIR}"
test -s "${SEED_ISO}"

save_state "HOST_PREPARED" \
  "work_dir=${WORK_DIR}" "iso_path=${ISO_PATH}" "seed_iso=${SEED_ISO}" \
  "shared_dir_host=${SHARED_DIR}" "mount_point_guest=/mnt/utm" \
  "guest_user=${GUEST_USER}" "guest_hostname=${GUEST_HOSTNAME}" \
  "ssh_alias=${SSH_ALIAS}" "ssh_host_port=${SSH_HOST_PORT}" "ssh_key_path=${SSH_KEY_PATH}" \
  "vm_name=${VM_NAME}" "vscode_requested=${VSCODE_REQUESTED}"
```

- **Verification & Success criteria:** UTM signature valid, ISO SHA-256 matches `SHA256SUMS`, `user-data` passes Ruby YAML + required-key checks, `seed.iso` non-empty, `state.json` records `HOST_PREPARED`.
- **Failure / Recovery:** Retry corrupted downloads max 2 times; abort if checksum mismatch persists.

---

### Stage 5: `VM_CREATED` (Programmatic UTM VM Provisioning)

- **Preconditions:** `HOST_PREPARED` passed.
- **Student approval required:** Only if macOS shows the first-time Automation permission dialog (Terminal → UTM).
- **Exact operations:** Write and run `${WORK_DIR}/create_vm.applescript`.

> **Critical UTM quoting rule (verified in `UTMQemuConfiguration+Arguments.swift`):** UTM splits every `qemu additional arguments` `argument string` on unquoted whitespace. Therefore `vmlinuzPath`, `initrdPath`, and the multi-word `kernelAppend` **must** be wrapped in literal double quotes (`"\"" & ... & "\""`) inside `argument string`.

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

        set q to "\""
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
                {argument string:(q & vmlinuzPath & q), file urls:{vmlinuzFile}}, ¬
                {argument string:"-initrd", file urls:{}}, ¬
                {argument string:(q & initrdPath & q), file urls:{initrdFile}}, ¬
                {argument string:"-append", file urls:{}}, ¬
                {argument string:(q & kernelAppend & q), file urls:{}}¬
            }¬
        }}

        -- Bind VirtFS shared directory with macOS security-scoped bookmark
        update registry newVM with {sharedDirFile}

        return id of newVM
    end tell
end run
```

Invoke and verify:
```bash
set -euo pipefail
KERNEL_APPEND="autoinstall ds=nocloud cloud-config-url=/dev/null console=tty1 console=ttyS0,115200n8 ---"
VM_UUID="$(run_with_timeout 60 osascript "${WORK_DIR}/create_vm.applescript" \
  "${VM_NAME}" "${VM_RAM_MIB}" "${VM_CPUS}" "65536" "${SSH_HOST_PORT}" \
  "${ISO_PATH}" "${SEED_ISO}" "${SHARED_DIR}" \
  "${BOOT_DIR}/vmlinuz" "${BOOT_DIR}/initrd" "${KERNEL_APPEND}")"

test -n "${VM_UUID}"
run_with_timeout 30 /Applications/UTM.app/Contents/MacOS/utmctl status "${VM_UUID}"
run_with_timeout 30 osascript -e "tell application \"UTM\" to get {name, backend, status} of virtual machine id \"${VM_UUID}\""
save_state "VM_CREATED" "vm_uuid=${VM_UUID}"
```

- **Success criteria:** Valid `${VM_UUID}`, `backend` is `qemu`, `status` is `stopped`, `state.json` records `VM_CREATED`.
- **Failure / Recovery:** Error `-1743` → ask student to enable Terminal → UTM under *System Settings → Privacy & Security → Automation*, then retry. Never blindly edit `config.plist`.

---

### Stage 6: `UBUNTU_INSTALLED` (Unattended Installation, Serial Monitoring, and Media Detachment)

- **Preconditions:** `VM_CREATED` passed.
- **Student approval required:** No (unless an unrecoverable boot error requires student decision).
- **Exact operations:**

#### 6.1. Boot Installer, Capture PTTY Serial Output, and Poll With Hard Timeout (45 min)

```bash
set -euo pipefail
UTMCTL="/Applications/UTM.app/Contents/MacOS/utmctl"
SERIAL_LOG="${LOG_DIR}/install-serial.log"
: > "${SERIAL_LOG}"

"${UTMCTL}" start "${VM_UUID}" --hide
sleep 4

SERIAL_TTY="$(osascript -e "tell application \"UTM\" to get address of serial port 1 of virtual machine id \"${VM_UUID}\"" 2>/dev/null || true)"
SERIAL_PID=""
cleanup_serial() {
  [ -n "${SERIAL_PID}" ] && kill "${SERIAL_PID}" 2>/dev/null || true
}
trap cleanup_serial EXIT

if [ -n "${SERIAL_TTY}" ] && [ -c "${SERIAL_TTY}" ]; then
  cat "${SERIAL_TTY}" >> "${SERIAL_LOG}" 2>/dev/null &
  SERIAL_PID=$!
fi

# Bounded polling: up to 45 minutes (135 * 20s).
# Autoinstall uses `shutdown: poweroff`, so completion transitions VM status to `stopped`.
INSTALL_OK=0
FATAL_ERR=0
for i in $(seq 1 135); do
  ST="$("${UTMCTL}" status "${VM_UUID}" 2>/dev/null | tr -d '\r' || echo unknown)"
  if [ "${ST}" = "stopped" ]; then
    INSTALL_OK=1
    break
  fi
  if grep -qE "Unable to find a medium containing a live file system|Subiquity.*crash|autoinstall.*failed" "${SERIAL_LOG}" 2>/dev/null; then
    FATAL_ERR=1
    "${UTMCTL}" stop "${VM_UUID}" --force || true
    break
  fi
  sleep 20
done

cleanup_serial
trap - EXIT

if [ "${FATAL_ERR}" -eq 1 ]; then
  echo "FATAL installer error detected in ${SERIAL_LOG}:" >&2
  tail -n 40 "${SERIAL_LOG}" >&2
  exit 1
fi
if [ "${INSTALL_OK}" -ne 1 ]; then
  echo "TIMEOUT: Ubuntu installation did not finish within 45 minutes." >&2
  tail -n 40 "${SERIAL_LOG}" >&2
  exit 1
fi
```

> **Single clean fallback if `casper` reports `Unable to find a medium containing a live file system`:**
> Do **not** use an HTTP `url=` RAM-download fallback (downloading a 3.1 GB ISO into RAM will OOM 3–4 GiB VMs). Instead, ensure the VM is stopped, switch the removable Ubuntu ISO drive's `interface` from `USB` to `IDE` (AHCI optical on `q35`) via AppleScript `update configuration`, and retry Stage 6.1 once. If it still fails, stop and report the serial log to the student.

#### 6.2. Detach Installation Media and Clear Temporary Kernel Boot Arguments

Write `${WORK_DIR}/detach_install_media.applescript`:
```applescript
on run argv
    set vmId to item 1 of argv
    tell application "UTM"
        set targetVM to virtual machine id vmId
        if (status of targetVM) is not stopped then
            error "VM must be stopped before updating configuration"
        end if
        set cfg to configuration of targetVM

        -- Keep only the non-removable installed VirtIO disk
        set keptDrives to {}
        repeat with d in (drives of cfg)
            if (removable of d) is false then
                set end of keptDrives to d
            end if
        end repeat
        set drives of cfg to keptDrives

        -- Remove temporary -kernel / -initrd / -append so VM boots from disk via UEFI
        set qemu additional arguments of cfg to {}

        update configuration targetVM with cfg
    end tell
end run
```

Invoke, verify detachment, boot from virtual disk, and **positively verify** both `qemu-guest-agent` capabilities and the unique Subiquity completion marker (`/etc/ac-setup-install-id`). A stopped VM alone never counts as a completed installation:

```bash
set -euo pipefail
run_with_timeout 60 osascript "${WORK_DIR}/detach_install_media.applescript" "${VM_UUID}"

# Verify exactly 1 drive remains and 0 additional QEMU args remain
DETACH_CHECK="$(run_with_timeout 30 osascript -e "tell application \"UTM\" to set c to configuration of virtual machine id \"${VM_UUID}\"
tell application \"UTM\" to return (count of drives of c) & \",\" & (count of qemu additional arguments of c)")"
test "${DETACH_CHECK}" = "1,0"

run_with_timeout 60 "${UTMCTL}" start "${VM_UUID}" --hide

# Bounded wait (max 5 minutes) for SSH port on 127.0.0.1
BOOT_OK=0
for _ in $(seq 1 60); do
  if nc -z -w 2 127.0.0.1 "${SSH_HOST_PORT}" 2>/dev/null; then
    BOOT_OK=1
    break
  fi
  sleep 5
done
test "${BOOT_OK}" -eq 1

# Validate qemu-guest-agent channel, root execution, output capture, and exit-code propagation
QGA_UID=""
for _ in $(seq 1 18); do
  QGA_UID="$(run_with_timeout 20 "${UTMCTL}" exec "${VM_UUID}" --cmd /usr/bin/id -u 2>/dev/null | tr -d '\r\n' || true)"
  [ "${QGA_UID}" = "0" ] && break
  sleep 5
done
test "${QGA_UID}" = "0"

set +e
run_with_timeout 20 "${UTMCTL}" exec "${VM_UUID}" --cmd /bin/sh -c 'exit 42' >/dev/null 2>&1
QGA_RC=$?
set -e
test "${QGA_RC}" -eq 42

# Positive installation completion proof: verify unique Subiquity late-command marker
MARKER="$(run_with_timeout 20 "${UTMCTL}" exec "${VM_UUID}" --cmd /bin/cat /etc/ac-setup-install-id | tr -d '\r\n')"
test "${MARKER}" = "${INSTALL_ID}"

save_state "UBUNTU_INSTALLED"
```

- **Success criteria:** Removable ISOs and temporary kernel args detached (`1,0`), VM boots from disk, `127.0.0.1:${SSH_HOST_PORT}` responds, `utmctl exec` proves root execution (`id -u == 0`), output capture, and exit-code propagation (`42`), `/etc/ac-setup-install-id` matches `${INSTALL_ID}`, and state file records `UBUNTU_INSTALLED`.
- **Failure / Recovery:** Inspect `${SERIAL_LOG}`. Never advance if `/etc/ac-setup-install-id` or `utmctl exec` self-test fails; never delete the VM automatically without student approval.

---

### Stage 7: `SSH_VERIFIED` (Out-of-Band Host-Key Verification & Scoped SSH Config)

- **Preconditions:** `UBUNTU_INSTALLED` passed (including verified `utmctl exec`).
- **Student approval required:** Only if `~/.ssh/known_hosts` already contains a different key for `[127.0.0.1]:${SSH_HOST_PORT}` or `~/.ssh/config` has an unrelated conflicting `Host ${SSH_ALIAS}`.
- **Exact operations:**

#### 7.1. Verify Guest SSH Host Key Out-of-Band & Ensure Functional `sudo` Password

```bash
set -euo pipefail
UTMCTL="/Applications/UTM.app/Contents/MacOS/utmctl"

GUEST_HOST_PUBKEY="$(run_with_timeout 30 "${UTMCTL}" exec "${VM_UUID}" --cmd /bin/cat /etc/ssh/ssh_host_ed25519_key.pub | awk '{print $1, $2}')"
test -n "${GUEST_HOST_PUBKEY}"

# Cross-check with ssh-keyscan on 127.0.0.1:${SSH_HOST_PORT} (bounded 10s timeout)
SCANNED_KEY="$(ssh-keyscan -T 10 -t ed25519 -p "${SSH_HOST_PORT}" 127.0.0.1 2>/dev/null | awk '{print $2, $3}')"
test "${GUEST_HOST_PUBKEY}" = "${SCANNED_KEY}"

# Preserve known_hosts: scope comparison STRICTLY to [127.0.0.1]:${SSH_HOST_PORT}
KNOWN_HOSTS="${HOME}/.ssh/known_hosts"
touch "${KNOWN_HOSTS}" && chmod 644 "${KNOWN_HOSTS}"
cp "${KNOWN_HOSTS}" "${STATE_DIR}/known_hosts.bak.$(date +%Y%m%d%H%M%S)"
EXISTING_HOST_LINES="$(ssh-keygen -F "[127.0.0.1]:${SSH_HOST_PORT}" -f "${KNOWN_HOSTS}" 2>/dev/null || true)"
if [ -n "${EXISTING_HOST_LINES}" ]; then
  if ! printf '%s\n' "${EXISTING_HOST_LINES}" | grep -Fq -- "${GUEST_HOST_PUBKEY}"; then
    echo "CONFLICT: Existing known_hosts entry for [127.0.0.1]:${SSH_HOST_PORT} differs; require explicit student approval before replacing." >&2
    exit 1
  fi
else
  printf '[127.0.0.1]:%s %s\n' "${SSH_HOST_PORT}" "${GUEST_HOST_PUBKEY}" >> "${KNOWN_HOSTS}"
fi

# Ensure the student account has an active password for functional sudo (zero NOPASSWD:ALL)
PW_STATUS="$(run_with_timeout 30 "${UTMCTL}" exec "${VM_UUID}" --cmd /usr/bin/passwd -S "${GUEST_USER}" | awk '{print $2}')"
if [ "${PW_STATUS}" != "P" ]; then
  # Prompt directly on /dev/tty with xtrace disabled (secrets never logged or visible to the AI)
  (
    set -euo pipefail
    set +x
    stty -echo < /dev/tty
    trap 'stty echo < /dev/tty; unset pw1 pw2' EXIT
    pw_ok=0
    for _ in 1 2 3; do
      printf 'Ubuntu jelszó beállítása (sudo használathoz): ' > /dev/tty
      IFS= read -r pw1 < /dev/tty || true
      printf '\nUbuntu jelszó újra: ' > /dev/tty
      IFS= read -r pw2 < /dev/tty || true
      printf '\n' > /dev/tty
      if [ -z "${pw1}" ]; then
        printf 'Hiba: a jelszó nem lehet üres.\n' > /dev/tty
        continue
      fi
      if [ "${pw1}" != "${pw2}" ]; then
        printf 'Hiba: a két jelszó nem egyezik.\n' > /dev/tty
        continue
      fi
      pw_ok=1
      break
    done
    if [ "${pw_ok}" -ne 1 ]; then
      echo "ERROR: Valid confirmed password not provided; refusing to call chpasswd." >&2
      exit 1
    fi
    printf '%s:%s\n' "${GUEST_USER}" "${pw1}" | run_with_timeout 30 "${UTMCTL}" exec "${VM_UUID}" --input --cmd /usr/sbin/chpasswd
    unset pw1 pw2
  )
  PW_STATUS="$(run_with_timeout 30 "${UTMCTL}" exec "${VM_UUID}" --cmd /usr/bin/passwd -S "${GUEST_USER}" | awk '{print $2}')"
fi
test "${PW_STATUS}" = "P"
# Verify intended sudo policy: student in sudo group AND no NOPASSWD rule granted
run_with_timeout 30 "${UTMCTL}" exec "${VM_UUID}" --cmd /usr/bin/id -nG "${GUEST_USER}" | tr ' ' '\n' | grep -qx 'sudo'
if run_with_timeout 30 "${UTMCTL}" exec "${VM_UUID}" --cmd /bin/sh -c "grep -RqsE 'NOPASSWD' /etc/sudoers.d/ 2>/dev/null"; then
  echo "ERROR: Unexpected NOPASSWD rule found in /etc/sudoers.d/" >&2
  exit 1
fi
```

#### 7.2. Idempotently Prepend Scoped Block in `~/.ssh/config` (First-Match Precedence & Conflict Check)

```bash
set -euo pipefail
SSH_CONFIG="${HOME}/.ssh/config"
touch "${SSH_CONFIG}" && chmod 600 "${SSH_CONFIG}"
cp "${SSH_CONFIG}" "${STATE_DIR}/ssh_config.bak.$(date +%Y%m%d%H%M%S)"

# Strip any previous managed block for this alias
STRIPPED_CFG="${WORK_DIR}/ssh_config.stripped"
awk -v b="# BEGIN ${SSH_ALIAS} (managed by ac-linux-setup)" \
    -v e="# END ${SSH_ALIAS} (managed by ac-linux-setup)" '
  $0 == b { skip=1; next }
  $0 == e { skip=0; next }
  !skip { print }
' "${SSH_CONFIG}" > "${STRIPPED_CFG}"

# Refuse to shadow an unrelated pre-existing Host alias
if grep -iEq "^[[:space:]]*Host[[:space:]].*([[:space:]]|^)${SSH_ALIAS}([[:space:]]|$)" "${STRIPPED_CFG}"; then
  echo "CONFLICT: Unrelated Host '${SSH_ALIAS}' already exists in ${SSH_CONFIG}; choose a different alias." >&2
  exit 1
fi

# Prepend managed block at the TOP so it takes precedence over any earlier Host * wildcard
TMP_CFG="${WORK_DIR}/ssh_config.new"
cat > "${TMP_CFG}" <<EOF
# BEGIN ${SSH_ALIAS} (managed by ac-linux-setup)
Host ${SSH_ALIAS}
    HostName 127.0.0.1
    Port ${SSH_HOST_PORT}
    User ${GUEST_USER}
    IdentityFile ${SSH_KEY_PATH}
    IdentitiesOnly yes
    StrictHostKeyChecking yes
# END ${SSH_ALIAS} (managed by ac-linux-setup)

EOF
cat "${STRIPPED_CFG}" >> "${TMP_CFG}"
chmod 600 "${TMP_CFG}"
mv -f "${TMP_CFG}" "${SSH_CONFIG}"
```

#### 7.3. Verify Effective Config, Strict Loopback-Only Binding, and Noninteractive Login

```bash
set -euo pipefail
ssh -G "${SSH_ALIAS}" | grep -E '^(hostname|port|user|identityfile|identitiesonly|stricthostkeychecking) '

# Verify at least one 127.0.0.1:<port> listener AND reject ANY non-127.0.0.1 listener (wildcard, LAN, VPN, IPv6)
LISTEN_ADDRS="$(run_with_timeout 15 lsof -nP -iTCP:"${SSH_HOST_PORT}" -sTCP:LISTEN | awk 'NR>1 {print $9}')"
test -n "${LISTEN_ADDRS}"
FOUND_LOOPBACK=0
while IFS= read -r addr; do
  [ -z "${addr}" ] && continue
  if [ "${addr}" = "127.0.0.1:${SSH_HOST_PORT}" ]; then
    FOUND_LOOPBACK=1
  else
    echo "ERROR: Unexpected non-loopback listener on port ${SSH_HOST_PORT}: ${addr}" >&2
    exit 1
  fi
done <<< "${LISTEN_ADDRS}"
test "${FOUND_LOOPBACK}" -eq 1

SSH_OPTS="-o BatchMode=yes -o ConnectTimeout=10 -o ServerAliveInterval=5 -o ServerAliveCountMax=3"
run_with_timeout 20 ssh ${SSH_OPTS} "${SSH_ALIAS}" true
test "$(run_with_timeout 20 ssh ${SSH_OPTS} "${SSH_ALIAS}" 'id -un')" = "${GUEST_USER}"
test "$(run_with_timeout 20 ssh ${SSH_OPTS} "${SSH_ALIAS}" 'uname -m')" = "x86_64"
save_state "SSH_VERIFIED"
```

- **Success criteria:** Noninteractive SSH exits `0`, guest reports expected hostname, `${GUEST_USER}`, and `x86_64`, host listener is bound strictly to `127.0.0.1`, `state.json` records `SSH_VERIFIED`.
- **Failure / Recovery:** Check `sshd` via `utmctl exec "${VM_UUID}" --cmd /bin/systemctl status ssh`, check `~/.ssh/config` permissions (`600`), never disable `StrictHostKeyChecking`.

---

### Stage 8: `WORKSPACE_VERIFIED` (Mandatory VirtFS `/mnt/utm` + `bindfs` Fallback)

- **Preconditions:** `SSH_VERIFIED` passed.
- **Student approval required:** No.
- **Exact operations:** Run root-level mount configuration via `utmctl exec` (no `NOPASSWD:ALL` needed on the student user!), and run all normal-user read/write tests via `ssh "${SSH_ALIAS}"` without `sudo`.

#### 8.1. Verify Kernel 9p Support, Guard `/mnt/utm`, and Try Direct 9p Mount

```bash
set -euo pipefail
UTMCTL="/Applications/UTM.app/Contents/MacOS/utmctl"

"${UTMCTL}" exec "${VM_UUID}" --input --cmd /bin/bash -s <<'EOF'
set -euo pipefail
modprobe 9p 9pnet_virtio || true
grep -q 9p /proc/filesystems
mkdir -p /mnt/utm
if ! mountpoint -q /mnt/utm; then
  chmod 0555 /mnt/utm
fi
cp /etc/fstab "/etc/fstab.bak.$(date +%Y%m%d%H%M%S)"
if ! grep -Eq '^[[:space:]]*share[[:space:]]+/mnt/utm[[:space:]]+9p' /etc/fstab; then
  echo 'share /mnt/utm 9p trans=virtio,version=9p2000.L,rw,_netdev,nofail,auto 0 0' >> /etc/fstab
fi
systemctl daemon-reload
mount /mnt/utm || mount -a
mountpoint -q /mnt/utm
EOF
```

#### 8.2. Test Normal-User Write Access; Apply `bindfs` Fallback If Blocked

```bash
PROBE=".ac_setup_probe_$(date +%s)_$$.tmp"
MOUNT_MODE="9p-direct"

if ! ssh -o BatchMode=yes "${SSH_ALIAS}" "echo guest-write-ok > '/mnt/utm/${PROBE}' && rm -f '/mnt/utm/${PROBE}'"; then
  MOUNT_MODE="9p-bindfs"
  "${UTMCTL}" exec "${VM_UUID}" --input --cmd /bin/bash -s -- "${GUEST_USER}" <<'EOF'
set -euo pipefail
GUEST_USER="$1"
GUEST_UID="$(id -u "${GUEST_USER}")"
GUEST_GID="$(id -g "${GUEST_USER}")"
RAW_UID="$(stat -c '%u' /mnt/utm)"
RAW_GID="$(stat -c '%g' /mnt/utm)"

apt-get update
DEBIAN_FRONTEND=noninteractive apt-get install -y bindfs

umount /mnt/utm
mkdir -p /mnt/utm-raw /mnt/utm
chmod 0555 /mnt/utm-raw /mnt/utm

# Enable user_allow_other in /etc/fuse.conf
if grep -qE '^#?[[:space:]]*user_allow_other' /etc/fuse.conf; then
  sed -i 's/^#\?[[:space:]]*user_allow_other/user_allow_other/' /etc/fuse.conf
else
  echo 'user_allow_other' >> /etc/fuse.conf
fi

# Atomically replace any previous /mnt/utm or /mnt/utm-raw entries (idempotent, no duplicates)
cp /etc/fstab "/etc/fstab.bak.bindfs.$(date +%Y%m%d%H%M%S)"
awk '!/^[[:space:]]*(share[[:space:]]+\/mnt\/utm|\/mnt\/utm-raw[[:space:]]+\/mnt\/utm)/' /etc/fstab > /etc/fstab.new
cat >> /etc/fstab.new <<FSTAB
share /mnt/utm-raw 9p trans=virtio,version=9p2000.L,rw,_netdev,nofail,auto 0 0
/mnt/utm-raw /mnt/utm fuse.bindfs map=${RAW_UID}/${GUEST_UID}:@${RAW_GID}/@${GUEST_GID},allow_other,nofail,x-systemd.requires-mounts-for=/mnt/utm-raw 0 0
FSTAB
mv -f /etc/fstab.new /etc/fstab

systemctl daemon-reload
mount /mnt/utm-raw
mount /mnt/utm
mountpoint -q /mnt/utm-raw
mountpoint -q /mnt/utm
EOF
fi
```

#### 8.3. Mandatory Bidirectional & Normal-User Workspace Verification

```bash
set -euo pipefail
GUEST_PROBE=".ac_guest_probe_$(date +%s)_$$.tmp"
HOST_PROBE=".ac_host_probe_$(date +%s)_$$.tmp"

# 1. Confirm mount type and backing source
ssh -o BatchMode=yes "${SSH_ALIAS}" 'findmnt -T /mnt/utm'

# 2. Guest -> Host (ordinary user, no sudo)
ssh -o BatchMode=yes "${SSH_ALIAS}" "printf 'from-ubuntu\n' > '/mnt/utm/${GUEST_PROBE}'"
grep -qx 'from-ubuntu' "${SHARED_DIR}/${GUEST_PROBE}"

# 3. Host -> Guest
printf 'from-macos\n' > "${SHARED_DIR}/${HOST_PROBE}"
ssh -o BatchMode=yes "${SSH_ALIAS}" "grep -qx 'from-macos' '/mnt/utm/${HOST_PROBE}'"

# 4. Modify & delete from Ubuntu without sudo
ssh -o BatchMode=yes "${SSH_ALIAS}" "printf 'updated\n' >> '/mnt/utm/${HOST_PROBE}'"
grep -qx 'updated' "${SHARED_DIR}/${HOST_PROBE}"
ssh -o BatchMode=yes "${SSH_ALIAS}" "rm -f '/mnt/utm/${GUEST_PROBE}' '/mnt/utm/${HOST_PROBE}'"
test ! -e "${SHARED_DIR}/${GUEST_PROBE}" && test ! -e "${SHARED_DIR}/${HOST_PROBE}"

save_state "WORKSPACE_VERIFIED" "mount_mode=${MOUNT_MODE}"
```

- **Success criteria:** All checks pass without `sudo`, `chmod 777`, or `chown -R`; pre-existing files in `"${SHARED_DIR}"` untouched; `state.json` records `WORKSPACE_VERIFIED`.
- **Failure / Recovery:** Check UTM `directory share mode` (`VirtFS`) and `registry`, check `dmesg | grep -i 9p` and `/etc/fuse.conf`. Never declare ready if `/mnt/utm` fails.

---

### Stage 9: `TOOLCHAIN_VERIFIED` (Assembly Toolchain & Course-Specific Files)

- **Preconditions:** `WORKSPACE_VERIFIED` passed.
- **Student approval required:** No.
- **Exact operations:**

```bash
set -euo pipefail
UTMCTL="/Applications/UTM.app/Contents/MacOS/utmctl"

# Ensure base toolchain packages are present (using utmctl exec if any are missing)
"${UTMCTL}" exec "${VM_UUID}" --input --cmd /bin/bash -s <<'EOF'
set -euo pipefail
dpkg -s nasm gcc libc6-dev binutils >/dev/null 2>&1 || {
  apt-get update
  DEBIAN_FRONTEND=noninteractive apt-get install -y nasm gcc libc6-dev binutils
}
EOF

# Verify architecture, tools, and compile+execute minimal x86_64 assembly in /mnt/utm as ordinary user
ssh -o BatchMode=yes "${SSH_ALIAS}" '
  set -euo pipefail
  test "$(uname -m)" = "x86_64"
  test "$(dpkg --print-architecture)" = "amd64"
  nasm -v
  gcc --version | head -n 1
  ld --version | head -n 1

  TDIR="/mnt/utm/.ac_asm_test_$$"
  mkdir -p "${TDIR}"
  trap "rm -rf \"${TDIR}\"" EXIT

  cat > "${TDIR}/hello.asm" << "ASM"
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
ASM

  nasm -f elf64 "${TDIR}/hello.asm" -o "${TDIR}/hello.o"
  ld "${TDIR}/hello.o" -o "${TDIR}/hello"
  chmod +x "${TDIR}/hello"
  OUT="$("${TDIR}/hello")"
  test "${OUT}" = "AC-x86_64-OK"
  echo "ASM_EXEC_FROM_WORKSPACE=${OUT}"
'

save_state "TOOLCHAIN_VERIFIED"
```

- **Execution caveat:** If `findmnt -no OPTIONS /mnt/utm` shows `noexec` or 9p prevents direct execution from `/mnt/utm`, document this clearly in Hungarian and verify execution in `~/ac-bin` while keeping source files in `/mnt/utm`.
- **Course-specific files (`libio.a`, `io.inc`, `nlink`, `actest`):** Not included in this repository. Only install if the student provided authorized local files during `USER_INPUT` (verify `file` reports `ELF 64-bit LSB ... x86-64`). Otherwise clearly distinguish **Base Linux development environment ready** vs. **Course-specific files pending**.

---

### Stage 10: `REBOOT_VERIFIED` (Proven Reboot via `boot_id` + Repeated Workspace & Toolchain Checks)

- **Preconditions:** `TOOLCHAIN_VERIFIED` passed.
- **Student approval required:** No.
- **Exact operations:**

```bash
set -euo pipefail
UTMCTL="/Applications/UTM.app/Contents/MacOS/utmctl"

# Capture kernel boot_id before reboot
SSH_OPTS="-o BatchMode=yes -o ConnectTimeout=5 -o ServerAliveInterval=5 -o ServerAliveCountMax=2"
BOOT_ID_BEFORE="$(run_with_timeout 20 ssh ${SSH_OPTS} "${SSH_ALIAS}" 'cat /proc/sys/kernel/random/boot_id')"
test -n "${BOOT_ID_BEFORE}"

# Trigger clean reboot inside guest
run_with_timeout 30 "${UTMCTL}" exec "${VM_UUID}" --cmd /sbin/reboot || true

# Poll directly until a DIFFERENT kernel boot_id is observed (eliminates pre-shutdown SSH race)
BOOT_ID_AFTER=""
for _ in $(seq 1 60); do
  CANDIDATE_ID="$(run_with_timeout 15 ssh ${SSH_OPTS} "${SSH_ALIAS}" 'cat /proc/sys/kernel/random/boot_id' 2>/dev/null || true)"
  if [ -n "${CANDIDATE_ID}" ] && [ "${CANDIDATE_ID}" != "${BOOT_ID_BEFORE}" ]; then
    BOOT_ID_AFTER="${CANDIDATE_ID}"
    break
  fi
  sleep 5
done
test -n "${BOOT_ID_AFTER}"
test "${BOOT_ID_BEFORE}" != "${BOOT_ID_AFTER}"

# Repeat mandatory workspace + normal-user bidirectional write + NASM assembly checks after reboot
REBOOT_PROBE=".ac_reboot_probe_$(date +%s)_$$.tmp"
ssh -o BatchMode=yes "${SSH_ALIAS}" "
  set -euo pipefail
  test \"\$(uname -m)\" = 'x86_64'
  mountpoint -q /mnt/utm
  if [ '${MOUNT_MODE}' = '9p-bindfs' ]; then
    mountpoint -q /mnt/utm-raw
  fi
  printf 'reboot-ok\n' > '/mnt/utm/${REBOOT_PROBE}'

  TDIR='/mnt/utm/.ac_asm_reboot_\$\$'
  mkdir -p \"\${TDIR}\"
  trap 'rm -rf \"\${TDIR}\"' EXIT
  cat > \"\${TDIR}/r.asm\" << 'ASM'
global _start
section .text
_start:
    mov rax, 60
    xor rdi, rdi
    syscall
ASM
  nasm -f elf64 \"\${TDIR}/r.asm\" -o \"\${TDIR}/r.o\"
  ld \"\${TDIR}/r.o\" -o \"\${TDIR}/r\"
  chmod +x \"\${TDIR}/r\"
  \"\${TDIR}/r\"
"
grep -qx 'reboot-ok' "${SHARED_DIR}/${REBOOT_PROBE}"
ssh -o BatchMode=yes "${SSH_ALIAS}" "rm -f '/mnt/utm/${REBOOT_PROBE}'"
test ! -e "${SHARED_DIR}/${REBOOT_PROBE}"

save_state "REBOOT_VERIFIED" "boot_id=${BOOT_ID_AFTER}"
```

- **Success criteria:** VM reboots cleanly, SSH reconnects without prompts, `/mnt/utm` (and `/mnt/utm-raw` if `bindfs`) auto-mounts, normal-user writes persist, `state.json` records `REBOOT_VERIFIED`.
- **Failure / Recovery:** Inspect `findmnt --verify` and `journalctl -b -u mnt-utm.mount` via `utmctl exec`, fix `/etc/fstab`, and re-run `REBOOT_VERIFIED`.

---

### Stage 11: `COMPLETE` (Optional VS Code, Cleanup, Checklist, and Hungarian Handoff)

- **Preconditions:** `REBOOT_VERIFIED` passed.
- **Student approval required:** Only for first-time VS Code Remote-SSH platform/trust dialogs if VS Code is enabled.

#### 11.1. Optional VS Code Remote-SSH Setup (Only If Approved)

```bash
CODE_BIN="$(command -v code || echo '/Applications/Visual Studio Code.app/Contents/Resources/app/bin/code')"
if [ "${VSCODE_REQUESTED}" = "true" ] && [ -x "${CODE_BIN}" ]; then
  "${CODE_BIN}" --install-extension ms-vscode-remote.remote-ssh
  "${CODE_BIN}" --folder-uri "vscode-remote://ssh-remote+${SSH_ALIAS}/mnt/utm"
fi
```
*(Never overwrite VS Code settings/extensions. Optional VS Code failure does **not** invalidate a verified terminal environment.)*

#### 11.2. Safe Cleanup of Temporary Artifacts

Remove **only** temporary directories created during this setup:
- Temporary repository clone (`ac-docs.*`)
- `${WORK_DIR}` (contains `seed.iso`, `vmlinuz`, `initrd`, temporary `.applescript` files, downloaded `UTM.dmg`, and downloaded ISO)

**NEVER remove:** the installed UTM VM/disk, `"${SHARED_DIR}"` or its contents, `~/.ssh/id_ed25519_ac_server`, `~/.ssh/config`, `~/.ssh/known_hosts`, or `${STATE_FILE}`.

```bash
rm -rf "${WORK_DIR}"
save_state "COMPLETE"
```

#### 11.3. Final Mandatory Acceptance Checklist

Confirm every item is **PASS** before reporting success:
- [ ] UTM installed, code-signed, and operational
- [ ] VM uses QEMU backend with `x86_64` architecture
- [ ] Ubuntu Server 24.04.5 LTS (`amd64`) installed unattended
- [ ] VM boots cleanly from installed virtual disk (ISOs & temp kernel args removed)
- [ ] Noninteractive SSH (`ssh -o BatchMode=yes <alias> true`) succeeds
- [ ] SSH port forwarding bound strictly to `127.0.0.1`
- [ ] Correct student account active with key-only SSH and no permanent `NOPASSWD:ALL`
- [ ] `/mnt/utm` mounted via VirtFS/9p (or 9p + `bindfs`)
- [ ] Bidirectional file visibility verified between macOS and `/mnt/utm`
- [ ] Normal-user write/modify/delete verified without `sudo`
- [ ] Mounting persists across full VM reboot
- [ ] `nasm`, `gcc`, `libc6-dev`, `binutils` installed and verified
- [ ] Minimal `x86_64` assembly program assembled, linked, and executed successfully
- [ ] Course-specific tools (`libio.a`, `io.inc`, `nlink`, `actest`) verified **or** explicitly reported as pending
- [ ] Optional VS Code Remote-SSH configured (if approved) **or** skipped
- [ ] Pre-existing student files preserved untouched

#### 11.4. Concise Hungarian Completion Report

Deliver a concise Hungarian summary to the student including:
1. **Állapot:** Alap Linux + x86_64 Assembly környezet kész (és külön jelezve, ha a tantárgyi fájlok — `libio.a`, `io.inc`, `nlink`, `actest` — még hiányoznak).
2. **VM indítása:** `/Applications/UTM.app/Contents/MacOS/utmctl start "<VM_NAME>"` (vagy UTM Play gomb).
3. **VM biztonságos leállítása:** `/Applications/UTM.app/Contents/MacOS/utmctl stop "<VM_NAME>" --request` (vagy Ubuntu-n belül `sudo poweroff`).
4. **SSH csatlakozás:** `ssh <SSH_ALIAS>`
5. **Megosztott munkakönyvtár:** Ubuntu `/mnt/utm` ↔ macOS `<SHARED_DIR>`.
6. **VS Code megnyitása (ha be lett állítva):** `code --folder-uri "vscode-remote://ssh-remote+<SSH_ALIAS>/mnt/utm"`
7. **Telepített eszközök** és **hiányzó opcionális / tantárgyi komponensek**.
8. **Hibaelhárító parancsok:** `utmctl status "<VM_NAME>"`, `ssh -v <SSH_ALIAS> true`, `ssh <SSH_ALIAS> "findmnt -T /mnt/utm"`, `ssh <SSH_ALIAS> "uname -m"`.
