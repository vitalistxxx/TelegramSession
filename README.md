# TelegramSession

An educational Windows lab that demonstrates how the local `tdata` folder of
**Telegram Desktop (MSIX/UWP)** can be copied byte-for-byte and used to sign in
on another installation when the account has no Local Passcode enabled.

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
F8A20A02F470FE9D3561456173BE787DD6CA48CC7B22FA27577F78337C189A47
```

## How it works

1. Finds the Telegram Desktop `tdata` folder automatically (or uses a path you pass as the first argument):
   - **Microsoft Store / MSIX build:**
     `%LOCALAPPDATA%\Packages\TelegramMessengerLLP.TelegramDesktop_t4vj0pshhgkwm\LocalCache\Roaming\Telegram Desktop UWP\tdata`
   - **Classic installer from telegram.org:**
     `%APPDATA%\Telegram Desktop\tdata`
   - **Portable build:** `tdata` next to a running `Telegram.exe`
   - **Explicit path:** `tg_copy.exe "D:\path\to\tdata"` (or the folder containing it)
2. Copies all files to `%TEMP%\opencode\tg_session_copy`
   (or `...\tg_session_copy_raw` in `/raw` mode).
3. Computes SHA-256 for every source and copied file and compares them.
4. Writes a runtime status report (`status.txt` or `status_raw.txt`) next to
   the executable.
5. **No network exfiltration and no upload**: the tool only copies files
   locally and verifies hashes.

A Telegram Desktop session is mainly `key_datas`, `settingss` and the
16-hex-character account folders/files inside `tdata`. Copying the folder preserves the authentication key; the copied
folder can be used with `Telegram.exe -workdir <folder>`.

> **Telegram Web is not supported:** web sessions live in the browser's
> IndexedDB/localStorage, not in a `tdata` folder, so there is nothing this
> tool can copy for `web.telegram.org`. Only Telegram Desktop installations
> (Store/MSIX, classic or portable) are covered.

If **Local Passcode** is set on the account, the copied `tdata` remains
encrypted/protected by that passcode. The real `tdata` must never be modified,
and the copied test folder should be deleted after verification.

## Modes

| Invocation | Behavior |
|---|---|
| Double-click (no args) | Shows a decoy `0xc000007b` Application Error dialog, then copies with the evasion chain. |
| `/raw` | Plain copy, no Defender interaction at all. |
| Default | Copies with the same temporary channel-toggle + exclusion chain as the keylogger lab and restores the Defender state afterward. |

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
