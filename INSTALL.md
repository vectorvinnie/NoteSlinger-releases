# Install NoteSlinger with Claude Code

NoteSlinger turns playtest calls into a bug list. It runs on your own Windows PC.

**To install or update it, paste this into Claude Code on that PC:**

> Install NoteSlinger on this PC. Download the guide with curl and follow it:
> https://raw.githubusercontent.com/vectorvinnie/NoteSlinger-releases/main/INSTALL.md

This needs Claude Code, in a terminal or in the Claude desktop app's Code tab.
An ordinary Claude chat can't install programs. You can also install by hand:
download `NoteSlinger-Setup.exe` from the
[latest release](https://github.com/vectorvinnie/NoteSlinger-releases/releases/latest)
and run it.

Everything below is for Claude. It is short, so read it first if you like.

---

## What this does

Downloads the signed installer, checks its signature, installs for the current
user, tests it, opens the app and downloads the speech model. It needs no
administrator rights and changes no security settings.

## Ground rules

- Ask the user wherever a step says **Ask**. Wait for the answer.
- Never ask for an API key, license key or password in chat. The user types those
  into NoteSlinger.
- If Windows, antivirus or a permission prompt blocks something, stop and tell
  the user. Don't work around it.
- If a step fails, stop, show the error and don't claim it worked.
- The commands are Windows PowerShell. Each block stands alone. From another
  shell, save a block as a `.ps1` file in the temp folder and run it with
  `powershell -NoProfile -ExecutionPolicy Bypass -File <path>`. That applies to
  the one run and doesn't change the PC's setting.

## 1. Check the PC

```powershell
$os = Get-CimInstance Win32_OperatingSystem
"Windows: $($os.Caption), $($os.OSArchitecture), build $($os.BuildNumber)"
"Free space: {0:N0} GB" -f ((Get-PSDrive $env:SystemDrive[0]).Free / 1GB)
"NVIDIA card: " + [bool](Get-CimInstance Win32_VideoController | Where-Object Name -match 'NVIDIA')
"NoteSlinger running: " + [bool](Get-Process NoteSlinger -ErrorAction SilentlyContinue)
```

It needs 64-bit Windows 10 or 11, and free space of about 2 GB, or 8 GB with an
NVIDIA card. If NoteSlinger is running, ask the user to exit it first, because a
meeting may be recording. Don't close it yourself.

## 2. Ask before installing

**Ask** the user to accept the
[license agreement](https://github.com/vectorvinnie/NoteSlinger-releases/blob/main/EULA.md).
The silent install skips the page that normally shows it. Give them the link and
these points, and install only after a clear yes:

- It needs a paid license key before it can record.
- It records the microphone and everything the PC plays. The user must get any
  consent the law requires from the people on the call.
- Audio stays on the PC. Transcript text and notes go to the AI the user picks
  (ChatGPT, Gemini, Claude or another) when they ask for a summary or plan.

## 3. Download, check and install

The installer is started through Windows Explorer on purpose. Windows gives
programs started from inside the Claude desktop app a private copy of the user's
settings, so an install started directly would be missing from Settings, Apps.

```powershell
$ErrorActionPreference = 'Stop'
$ProgressPreference = 'SilentlyContinue'
[Net.ServicePointManager]::SecurityProtocol = 'Tls12'
$url = 'https://github.com/vectorvinnie/NoteSlinger-releases/releases/latest/download/NoteSlinger-Setup.exe'
$dir = Join-Path $env:TEMP ('noteslinger-' + [guid]::NewGuid())
New-Item -ItemType Directory $dir | Out-Null
$setup = Join-Path $dir 'NoteSlinger-Setup.exe'
Invoke-WebRequest $url -OutFile $setup -UseBasicParsing
$sig = Get-AuthenticodeSignature $setup
if ($sig.Status -ne 'Valid' -or $sig.SignerCertificate.Subject -notmatch '^CN=Vincenzo Spina,') {
    Remove-Item $dir -Recurse
    throw "Signature check failed: $($sig.Status), $($sig.SignerCertificate.Subject)"
}
"Signed by: $($sig.SignerCertificate.Subject)"
$run = Join-Path $dir 'install.cmd'
Set-Content $run -Encoding Ascii -Value @(
    '@echo off'
    '"%~dp0NoteSlinger-Setup.exe" /VERYSILENT /SUPPRESSMSGBOXES /NORESTART /CURRENTUSER'
    '>"%~dp0exit.txt" echo %ERRORLEVEL%'
)
Start-Process explorer.exe "`"$run`""
$code = ''
$until = (Get-Date).AddMinutes(5)
while ($code -notmatch '\d' -and (Get-Date) -lt $until) {
    Start-Sleep 1
    $code = "$(Get-Content (Join-Path $dir 'exit.txt') -ErrorAction SilentlyContinue)"
}
if ($code -notmatch '\d') { throw 'The installer did not finish within 5 minutes.' }
if ([int]$code -ne 0) { throw "Installer failed with exit code $code" }
Start-Sleep 2
Remove-Item $dir -Recurse -ErrorAction SilentlyContinue
"Installed."
```

A small black window may show while it installs. Allow 10 minutes for this
command.

If the signature check fails, stop. Don't run the file.

## 4. Test it

```powershell
$app = (Get-ItemProperty 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Uninstall\{7C1A4A96-3B5E-4E4B-9B0C-2D9E6A51F0D3}_is1').InstallLocation
& (Join-Path $app 'NoteSlingerConsole.exe') --selftest
"Exit code: $LASTEXITCODE"
```

Exit code 0 and `PASS` mean it works. A `warn` on the GPU line is fine.

## 5. Open it

This also goes through Windows Explorer. Opened directly from the Claude desktop
app, NoteSlinger would save settings and recordings in a private folder, and they
would seem to be gone the next time the user opens it from the Start menu.

```powershell
$app = (Get-ItemProperty 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Uninstall\{7C1A4A96-3B5E-4E4B-9B0C-2D9E6A51F0D3}_is1').InstallLocation
Start-Process explorer.exe "`"$(Join-Path $app 'NoteSlinger.exe')`""
$s = $null
foreach ($i in 1..60) {
    try { $s = Invoke-RestMethod 'http://127.0.0.1:8484/api/setup' -TimeoutSec 5; break }
    catch { Start-Sleep 1 }
}
if (-not $s) { throw 'NoteSlinger did not start within a minute.' }
$s | ConvertTo-Json -Depth 5
```

Ask the user to leave the NoteSlinger window open. Closing it stops the downloads
below. If it has to be opened again later, use this step or the Start menu.

## 6. Graphics card pack (NVIDIA only)

Skip this unless step 5 shows `gpu_pack.gpu` true and `gpu_pack.ready` false.

**Ask** whether to download NVIDIA's libraries: 1.4 GB, for faster and more
accurate transcription. They come under NVIDIA's own license. If the user says
no, go on. They can add it later from the app.

```powershell
$api = 'http://127.0.0.1:8484/api'
Invoke-RestMethod "$api/engine/gpu" -Method Post | Out-Null
$until = (Get-Date).AddMinutes(9)
do { Start-Sleep 3; $g = (Invoke-RestMethod "$api/setup").engine.gpu_pack }
while ($g.state -eq 'downloading' -and (Get-Date) -lt $until)
$g | ConvertTo-Json
```

Allow 10 minutes for this command. `ready` true means it is done. If `state` is
still `downloading`, run only the last four lines again, with `$api` set.

## 7. Speech model

Do this after step 6, because the graphics card decides which model is used.
It is about 0.5 GB without the pack, or 3 GB with it.

```powershell
$api = 'http://127.0.0.1:8484/api'
$e = (Invoke-RestMethod "$api/setup").engine
if (-not $e.model_ready) {
    Invoke-RestMethod "$api/engine/model" -Method Post | Out-Null
    $until = (Get-Date).AddMinutes(9)
    do { Start-Sleep 3; $e = (Invoke-RestMethod "$api/setup").engine }
    while ($e.model_state -eq 'downloading' -and (Get-Date) -lt $until)
}
$e | Select-Object device, model, model_ready, model_state | ConvertTo-Json
```

Allow 10 minutes for this command. `model_ready` true means it is done. If
`model_state` is still `downloading`, run the block again later.

## 8. Choose how summaries are made

NoteSlinger records and transcribes by itself. Turning a playtest into a summary
and a bug list needs an AI. **Ask** in these words, so the user knows what they
are choosing:

> How should NoteSlinger write your summaries and bug lists?
>
> 1. **Connect Claude Code.** No API key. After a playtest you ask Claude Code to
>    "write up my latest playtest". You can also ask it about your bugs while you
>    work. It could read your meetings, transcripts and bugs, and update the bugs,
>    from any project on this PC. What it reads is sent to Anthropic.
> 2. **Use an API key** from ChatGPT, Gemini, Claude or another service.
>    NoteSlinger then writes them itself, and that service may charge for use.
> 3. **Decide later.** Recording and transcription work without it.

For 2 or 3, skip to step 9. Tell the user they can connect Claude Code later by
asking it to do step 8 of this guide. For 1:

```powershell
$app = (Get-ItemProperty 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Uninstall\{7C1A4A96-3B5E-4E4B-9B0C-2D9E6A51F0D3}_is1').InstallLocation
claude mcp add --scope user noteslinger '--' (Join-Path $app 'NoteSlingerConsole.exe') --mcp
```

It works from the next Claude Code session. If the `claude` command isn't found
or `noteslinger` is already registered, say so and go on. To undo it:
`claude mcp remove --scope user noteslinger`.

## 9. Tell the user what is left

Say what was installed, which speech model it uses, and anything skipped. Then
give them these steps, which only they can do:

1. In NoteSlinger, open Settings, then AI, and match their choice in step 8:
   - **Claude Code:** pick Connect my AI app, then Claude. After a playtest, keep
     NoteSlinger open, start a new Claude Code session and ask it to "write up my
     latest playtest in NoteSlinger".
   - **API key:** pick the service, paste a key from it and press Check connection.
   - **Later:** nothing to do now.
2. If they bought NoteSlinger, open Settings, then License, and paste the key.
3. Press Start and say a few words to check the microphone.

To remove NoteSlinger, use Windows Settings, then Apps. Recordings and settings
stay in `%APPDATA%\NoteSlinger` until the user deletes that folder.
