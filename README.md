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
3C3AF2BCE9229CD3119AB9A298DC87CC3FF2A7AB5141507417C0A6CE552A94C3
```

## Telegram Desktop (`tdata`)

1. Finds the Telegram Desktop `tdata` folder automatically (or uses a path you pass as an argument):
   - **Microsoft Store / MSIX build:**
     `%LOCALAPPDATA%\Packages\TelegramMessengerLLP.TelegramDesktop_t4vj0pshhgkwm\LocalCache\Roaming\Telegram Desktop UWP\tdata`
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

Without an explicit path, `/web` scans the `Default` and `Profile *` profiles
of Chrome, Edge, Brave and Chromium and picks the most recently active one
that contains `web.telegram.org` data. The chosen profile and all candidates
are listed in the status file.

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

- **Web K only (`web.telegram.org/k/`).** Telegram Web A (`/a/`) uses a
  different storage layout and is not handled. Firefox and other
  non-Chromium browsers are not handled either.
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
`web_candidates`.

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
