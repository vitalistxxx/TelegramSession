# TelegramSession

An educational Windows lab that demonstrates how local **Telegram** session data can be copied byte-for-byte, verified with SHA-256, and reused from the copied folder:

- **Telegram Desktop:** the `tdata` folder (Microsoft Store/MSIX, classic installer or portable build).
- **Telegram Web K:** the browser profile data of `https://web.telegram.org/k/` (Chrome, Edge, Brave, Chromium, Vivaldi, Yandex, Opera and their Beta/Dev/Canary/Nightly builds).

> **For authorized local testing and education only.** Use only on accounts and
> machines you own. Never copy someone else's session. No data is uploaded or
> sent anywhere by this tool.

## Files

| File | Description |
|---|---|
| `tg_copy.cs` | Full source (single file). |
| `tg_copy.exe` | Prebuilt binary (`winexe`, manifest `asInvoker`). Plain copies (the default) run without elevation; `/evade` self-elevates through UAC. |

SHA-256 of `tg_copy.exe`:

```
869FA68080389030AAE4C6934CAA44FE17998E97C71CC998D3B6D94E12DB3D11
```

> **Downloaded the exe through a browser?** Windows adds Mark-of-the-Web to
> downloads, so SmartScreen may show "Windows protected your PC" (unknown
> publisher) for this unsigned binary. Run `Unblock-File .\tg_copy.exe` once
> in PowerShell after each download, or run the copy in this repository
> directly (local builds carry no Mark-of-the-Web). To download on another PC
> without Mark-of-the-Web:
>
> ```powershell
> curl.exe -L -o "$env:USERPROFILE\Downloads\tg_copy.exe" https://raw.githubusercontent.com/vitalistxxx/TelegramSession/main/tg_copy.exe
> ```

## Telegram Desktop (`tdata`)

1. Finds the Telegram Desktop `tdata` folder automatically (or uses a path you pass as an argument):
   - **Microsoft Store / MSIX build:** scans
     `%LOCALAPPDATA%\Packages\TelegramMessengerLLP.TelegramDesktop_*`
     for `LocalCache\Roaming\Telegram Desktop UWP\tdata` (the known package
     family name is included as a fallback)
   - **Classic installer from telegram.org:**
     `%APPDATA%\Telegram Desktop\tdata`
   - **Portable build:** `tdata` next to a running `Telegram.exe`
   - **Explicit path:** `tg_copy.exe "D:\path\to\tdata"` (or the folder containing it)
   - When more than one installed variant exists, the folder with the most
     recent file activity is selected.
2. Copies the session items (`key_datas`, `settingss` and the 16-hex-character
   account folders/files) to `%TEMP%\opencode\tg_session_copy`
   (or `...\tg_session_copy_raw` in `/raw` mode).
3. Streams every file through SHA-256 while copying, then re-hashes the
   destination file and compares the two hashes.
4. Writes a runtime status report (`status.txt` or `status_raw.txt`) next to
   the executable.
5. **No network exfiltration and no upload**: the tool only copies files
   locally and verifies hashes.

A Telegram Desktop session is mainly `key_datas`, `settingss` and the
16-hex-character account folders/files inside `tdata`. Copying the folder
preserves the authentication key; the copied folder can be used with
`Telegram.exe -workdir <folder>`.

If **Local Passcode** is set on the account, the copied `tdata` remains
encrypted/protected by that passcode. The real `tdata` must never be modified,
and the copied test folder should be deleted after verification.

## Telegram Web K (`web.telegram.org/k`)

Telegram Web has no `tdata` folder, so the `tdata` mode cannot copy it. The
Web K client keeps its session inside the browser profile:

- **Local Storage LevelDB** (`Local Storage\leveldb`): `dc1_auth_key` ...
  `dc5_auth_key`, `dc*_server_salt`, `user_auth`, `account1`,
  `number_of_accounts`, ...
- **IndexedDB** (`IndexedDB\https_web.telegram.org_0.indexeddb.leveldb` and
  `.blob`): databases `tweb-account-*` and `tweb-common`.

Run web mode with `/web`:

```
tg_copy.exe /web
```

or point it at a browser profile (profile folder or `User Data` folder):

```
tg_copy.exe /web "<user-data-dir>\Default"
```

Without an explicit path, `/web` scans these Chromium browser roots for
`Default` and `Profile *` profiles: Chrome (stable, Beta, Dev, Canary), Edge
(stable, Beta, Dev, Canary), Brave (stable, Beta, Nightly), Chromium, Vivaldi
and Yandex; Opera Stable and Opera GX are checked as direct profile folders.
It picks the most recently active profile that contains `web.telegram.org`
data. The chosen profile and all candidates are listed in the status file.
Any other Chromium profile (including a custom `--user-data-dir`) can be
passed explicitly as shown above.

`/auto` (and the no-argument double-click) checks both Telegram Desktop and
Telegram Web K and copies whichever source was used most recently; if only
one exists it is used. Passing a `tdata` folder or browser profile as a
positional argument selects that source instead.

It copies the following into `%TEMP%\opencode\tg_web_session_copy` (or
`...\tg_web_session_copy_raw` in `/raw` mode), laid out as a standalone
Chromium user-data folder:

| Source (in browser profile) | Copied to |
|---|---|
| `Local Storage\leveldb` | `Default\Local Storage\leveldb` |
| `IndexedDB\https_web.telegram.org_0.indexeddb.leveldb` | `Default\IndexedDB\https_web.telegram.org_0.indexeddb.leveldb` |
| `IndexedDB\https_web.telegram.org_0.indexeddb.blob` (if present) | `Default\IndexedDB\https_web.telegram.org_0.indexeddb.blob` |

Every copied file is hashed with SHA-256 while it is read and the destination
file is hashed again and compared. Results go to `status_web.txt` or
`status_web_raw.txt` (`files_copied`, `files_hash_matched`,
`files_hash_mismatched`). The LevelDB `LOCK` files are skipped because the
running browser holds a lock on them; the browser recreates them on start.

Open the copied session in Chrome or Edge with a separate user-data directory:

```
chrome.exe --user-data-dir="%TEMP%\opencode\tg_web_session_copy_raw" https://web.telegram.org/k/
```

(Plain mode is the default; `/web /evade` writes `tg_web_session_copy`.)
Or use `msedge.exe --user-data-dir=...`. In a lab test with Chrome, the copied
profile signed in to Web K without copying cookies.

Notes and limitations:

- **Telegram Web K (`web.telegram.org/k/`) is the tested client.** Web A
  (`/a/`) shares the same `web.telegram.org` origin folders, but Web A
  sign-in is untested. Firefox, Safari and other non-Chromium browsers are
  not scanned; pass a Chromium profile explicitly if it uses a custom data
  directory.
- `Local Storage\leveldb` is shared by every origin in that browser profile,
  so its copy also contains other sites' localStorage. IndexedDB is copied
  for `web.telegram.org` only.
- The copied folder contains live authentication keys. Keep it local, never
  commit or share it, and delete it after verification.
- The session belongs to the same account; Telegram can invalidate it at any
  time (for example from Active Sessions), in which case the copy stops
  working.

## Modes

Plain copy (raw) is the default: it never touches Defender and needs no
administrator rights or UAC. The Defender exclusion chain is opt-in with
`/evade`.

| Invocation | Behavior | Status file |
|---|---|---|
| Double-click (no args) | Shows a decoy `0xc000007b` Application Error dialog, then runs auto mode plain copy (most recently used of Telegram Desktop and Telegram Web K). | `status_raw.txt` or `status_web_raw.txt` |
| `/auto` | Auto mode plain copy, no Defender interaction. | `status_raw.txt` or `status_web_raw.txt` |
| `/raw` | Telegram Desktop plain copy, no Defender interaction. | `status_raw.txt` |
| `/web` | Telegram Web K plain copy, no Defender interaction. | `status_web_raw.txt` |
| `/auto /evade` | Auto mode with the temporary channel-toggle + exclusion chain of the keylogger lab (restores the Defender state afterward); self-elevates via UAC. | `status.txt` or `status_web.txt` |
| `/web /evade` | Telegram Web K copy with the evasion chain. | `status_web.txt` |
| `/raw /evade` | Telegram Desktop copy with the evasion chain. | `status.txt` |

Flags can be combined in any order; `/raw` is the default and only kept for
compatibility. A `tdata` or browser profile path can be added as a positional
argument; in auto mode it forces that source. Auto mode compares the newest
file timestamp of the Desktop `tdata` candidates with the newest file
timestamp of the Web K candidates. If no source is found the run ends with
state `src_missing` and exit code `2`. The decision is visible in the status
file as `auto: True`, `desktop_candidates`, `web_candidates` and an
`auto scan:` trace line.

Status reports include `kind` (`tdata` or `web`), `state`, `src`, `out`,
`files_copied`, `files_hash_matched`, `files_hash_mismatched` and
`bytes_copied`; web reports also include `browser`, `web_profile` and
`web_candidates`, and desktop candidates are listed in `desktop_candidates`
(`path@UTCtimestamp`). The status file is written next to the executable; if
that folder is read-only, it falls back to `%TEMP%\opencode\<status file>`.

## Portability and automatic behavior

- **OS:** Windows 10/11 with .NET Framework 4.x (included with Windows); the
  prebuilt binary only uses built-in Windows components.
- **No machine-specific paths or secrets** are compiled in: roots are built
  from the current Windows user's `%LOCALAPPDATA%`, `%APPDATA%` and `%TEMP%`.
  It only sees the current signed-in Windows user, not other users on the PC.
- **Sources:** Telegram Desktop needs `tdata` present (Store, classic,
  portable running, or explicit path). Telegram Web K needs a scanned
  Chromium profile where `web.telegram.org/k/` was opened (logged in for a
  restorable session) and whose files are readable; the browser may stay open
  because live LevelDB files are opened with shared read and the locked
  `LOCK` files are skipped.
- **Automatic mode:** with no arguments (double-click) or with `/auto`, the
  tool scans every supported Telegram Desktop and Web K location and copies
  the most recently used source without any flags. It does a plain copy: no
  Defender calls, no telemetry queries and no elevation. Auto mode uses a
  shallow timestamp scan of `tdata` (top-level files and folder timestamps)
  so detection stays fast even when the account cache is large.
- **Elevation:** the prebuilt `tg_copy.exe` uses an `asInvoker` manifest.
  Plain copies (`/auto`, `/raw`, `/web`) run as a normal user with no UAC
  prompt. Only `/evade` relaunches itself once through UAC (`runas`); if
  elevation is declined or unavailable it exits with code `4` (`not_admin`).
  The binary is not code-signed, so Windows labels the `/evade` UAC prompt
  with an unknown publisher; signing the binary is the only way to change
  that. A browser download also carries Mark-of-the-Web, which can trigger
  SmartScreen ("Windows protected your PC") or an "Open File - Security
  Warning"; run `Unblock-File .\tg_copy.exe` once after downloading.
- **Copy optimization:** source trees are walked once, destination folders
  are pre-created and files are copied in parallel (up to 4 workers). Every
  file is streamed through SHA-256 while copying and the destination is
  re-hashed to verify it. A global mutex prevents two runs at once. In plain
  mode the run performs no Defender event-log, WMI or `wevtutil` queries.
- **Output portability:** the copied `tg_web_session_copy*` folder is a
  standalone Chromium user-data folder and does not include Chrome's
  DPAPI-encrypted cookie database. It can be moved to another Windows machine
  and opened with `--user-data-dir`; cross-device sign-in should be verified
  on the second test device.
- **Not covered:** Linux/macOS, Firefox/Safari, mobile apps and other Windows
  user profiles.

## Exit codes

| Code | `state` | Meaning |
|---|---|---|
| `0` | `copied` | Copy finished and every file hash matched. |
| `1` | `error`, `copy_error`, other | Copy failed. |
| `2` | `src_missing`, `web_src_missing` | No desktop `tdata` or matching browser profile was found. |
| `3` | `copied_with_mismatch` | Copy finished but at least one SHA-256 mismatch was detected. |
| `4` | `not_admin` | `/evade` was requested but elevation was declined or unavailable. |
| `5` | (no status written) | Another instance already holds the global mutex. |

## Testing on another Windows device

1. Use a test Telegram account on a device you own. For Web K, sign in at
   `https://web.telegram.org/k/` in Chrome/Edge. For Desktop, sign in to
   Telegram Desktop.
2. Auto: run `tg_copy.exe /auto`. Confirm exit code `0`, `auto: True`,
   `mode: raw`, the expected `kind` and `files_hash_mismatched: 0` in
   `status_raw.txt` / `status_web_raw.txt`.
3. Web K: run `tg_copy.exe /web`, confirm exit code `0` and
   `status_web_raw.txt` with `files_hash_mismatched: 0`, then open the copy
   with a separate profile:
   `chrome.exe --user-data-dir="%TEMP%\opencode\tg_web_session_copy_raw" https://web.telegram.org/k/`
4. Desktop: run `tg_copy.exe /raw`, confirm exit code `0` and
   `status_raw.txt` with `files_hash_mismatched: 0`, then verify the copy with
   Telegram Desktop (`-workdir`).
5. Optional: run `tg_copy.exe /auto /evade` from an elevated prompt to test
   the Defender exclusion chain; it writes `status.txt` or `status_web.txt`.
6. Repeat with the browser closed and open, with a non-default browser
   profile, and on a second Windows 10/11 machine/VM to check cross-device
   restore.

## Build

Requires the .NET Framework 4.x compiler (`csc.exe`) shipped with Windows.

```powershell
$manifest = @'
<?xml version="1.0" encoding="utf-8"?>
<assembly manifestVersion="1.0" xmlns="urn:schemas-microsoft-com:asm.v1">
  <assemblyIdentity version="1.0.0.0" name="TG.SessionCopy"/>
  <trustInfo xmlns="urn:schemas-microsoft-com:asm.v2">
    <security>
      <requestedPrivileges xmlns="urn:schemas-microsoft-com:asm.v3">
        <requestedExecutionLevel level="asInvoker" uiAccess="false" />
      </requestedPrivileges>
    </security>
  </trustInfo>
</assembly>
'@
Set-Content -LiteralPath .\tg_copy.manifest -Value $manifest -Encoding UTF8
& 'C:\Windows\Microsoft.NET\Framework64\v4.0.30319\csc.exe' /nologo /target:winexe `
  /r:System.dll /r:System.Core.dll /r:System.Management.dll /r:System.Windows.Forms.dll `
  /win32manifest:.\tg_copy.manifest /out:.\tg_copy.exe .\tg_copy.cs
Remove-Item .\tg_copy.manifest
```

The prebuilt binary is built with `asInvoker`: plain modes (`/auto`, `/raw`,
`/web`, the default) run without elevation, and only `/evade` self-elevates
through UAC. If you prefer Windows to prompt before the process starts,
change `asInvoker` back to `requireAdministrator`; the code then runs already
elevated.
