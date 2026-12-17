# T5SoundsSwaper

Swap GTA V sound packs for FiveM or GTA V. Review both sound archives before applying changes.

**[Download T5SoundsSwaper 1.1.8 for Windows x64](https://github.com/T3GB/T5SoundsSwaper/releases/download/v1.1.8/T5SoundsSwaper-Setup.exe)** · 3.01 MiB

## Install

Run **T5SoundsSwaper-Setup.exe**, choose where to install the app and select **Create a desktop shortcut** if you want one. Setup also adds a Start menu shortcut.

## Apply a sound pack

1. Close GTA V and FiveM.
2. Open T5SoundsSwaper and locate the GTA V folder. You can stop the automatic scan and select the folder yourself.
3. Drop `RESIDENT.rpf` and `WEAPONS_PLAYER.rpf` into the app or browse for them.
4. Choose a backup folder, review the destination and apply the pack.

Keep the original archives so you can restore them later.

## Updates and verification

Open **Settings** and select **Check for updates**. You can also browse the [release history](https://github.com/T3GB/T5SoundsSwaper/releases).

<details>
<summary>Verify T5SoundsSwaper 1.1.8 with SHA-256</summary>

Run this command in PowerShell from your download folder and compare the result with the hash below.

```powershell
(Get-FileHash .\T5SoundsSwaper-Setup.exe -Algorithm SHA256).Hash
```

`18dbf2d69caf332bd15d49eb6be90fd3b27e031bb1c7a1847822f7a3ca440b87`

</details>
