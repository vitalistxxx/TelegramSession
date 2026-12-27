# TelegramSession

An educational Windows lab that demonstrates how local **Telegram** session data can be copied byte-for-byte, verified with SHA-256, and reused from the copied folder:

- **Telegram Desktop:** the `tdata` folder (Microsoft Store/MSIX, classic installer or portable build).
- **Telegram Web K:** the browser profile data of `https://web.telegram.org/k/` (Chrome, Edge, Brave or Chromium).

> **For authorized local testing and education only.** Use only on accounts and
> machines you own. Never copy someone else's session. No data is uploaded or
> sent anywhere by this tool.

## Files

| File | Description |
|---|---|
| `tg_copy.cs` | Full source (single file). |
| `tg_copy.exe` | Prebuilt binary (`winexe`, manifest `requireAdministrator`). |

SHA-256 of `tg_copy.exe`:

```
B8AEAEFEF59BD800A2DBE5C9027277321A9982EB315219765E6071F670898818
```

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
chrome.exe --user-data-dir="%TEMP%\opencode\tg_web_session_copy" https://web.telegram.org/k/
```

or `msedge.exe --user-data-dir=...`. In a lab test with Chrome, the copied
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

| Invocation | Behavior | Status file |
|---|---|---|
| Double-click (no args) | Shows a decoy `0xc000007b` Application Error dialog, then copies Telegram Desktop with the evasion chain. | `status.txt` |
| Default (`tg_copy.exe`) | Copies Telegram Desktop with the same temporary channel-toggle + exclusion chain as the keylogger lab and restores the Defender state afterward. | `status.txt` |
| `/raw` | Telegram Desktop plain copy, no Defender interaction at all. | `status_raw.txt` |
| `/web` | Copies a Telegram Web K browser profile with the evasion chain. | `status_web.txt` |
| `/web /raw` | Telegram Web K plain copy, no Defender interaction at all. | `status_web_raw.txt` |

Flags can be combined in any order. A `tdata` or browser profile path can be
added as a positional argument.

Status reports include `kind` (`tdata` or `web`), `state`, `src`, `out`,
`files_copied`, `files_hash_matched`, `files_hash_mismatched` and
`bytes_copied`; web reports also include `browser`, `web_profile` and
`web_candidates`. The status file is written next to the executable; if that
folder is read-only, it falls back to `%TEMP%\opencode\<status file>`.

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
- **Elevation:** the prebuilt `tg_copy.exe` has a `requireAdministrator`
  manifest, so Windows shows a UAC prompt on every start. The default
  (evasion) mode needs admin for Defender exclusions; `/raw` makes no
  Defender changes but still elevates under that manifest.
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
| `4` | `not_admin` | Evasion mode was requested without administrator rights. |
| `5` | (no status written) | Another instance already holds the global mutex. |

## Testing on another Windows device

1. Use a test Telegram account on a device you own. For Web K, sign in at
   `https://web.telegram.org/k/` in Chrome/Edge. For Desktop, sign in to
   Telegram Desktop.
2. Web K: run `tg_copy.exe /web /raw`, confirm exit code `0` and
   `status_web_raw.txt` with `files_hash_mismatched: 0`, then open the copy
   with a separate profile:
   `chrome.exe --user-data-dir="%TEMP%\opencode\tg_web_session_copy_raw" https://web.telegram.org/k/`
3. Desktop: run `tg_copy.exe /raw`, confirm exit code `0` and
   `status_raw.txt` with `files_hash_mismatched: 0`, then verify the copy with
   Telegram Desktop (`-workdir`).
4. Repeat with the browser closed and open, with a non-default browser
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
        <requestedExecutionLevel level="requireAdministrator" uiAccess="false" />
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

To build a non-elevated test binary that only uses raw mode, change
`requireAdministrator` to `asInvoker` in the manifest above. The evasion
(default) mode will then exit with code `4` unless the process is started
from an elevated prompt.
