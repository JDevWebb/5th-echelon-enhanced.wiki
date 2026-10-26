# Antivirus Warnings

Some antivirus programs, Microsoft Defender included, may flag `launcher.exe` or `uplay_r1_loader.dll`, with names like `Trojan:Win32/Wacatac.H!ml` or `Behaviour:Win32/DefenceEvasion.A!ml`. **These are false positives.**

## Why it happens

- The launcher installs a DLL into the game, and that DLL hooks the game so it talks to community servers instead of Ubisoft's. Cheats and malware do the same kinds of things.
- The files are new, and not yet code-signed.

A name ending in `!ml` is a machine-learning guess, and one starting with `Behaviour:` is a judgement on what the program did. Neither matched known malware. Every release is sent to Microsoft for review, and code-signing the Windows files, which stops most of these warnings, is on the way.

## Check your download is genuine

Before you trust it:

1. **Get it only from this project's [releases](https://github.com/JDevWebb/5th-echelon-enhanced/releases).** Not from a mirror, a Discord upload or a video description.
2. **Compare its checksum** with the release's `SHA256SUMS` file. In PowerShell, in the folder with the download:
   ```powershell
   Get-FileHash .\launcher.exe
   ```
   The hash must match the line for `launcher.exe` in `SHA256SUMS`.
3. **Optionally, check it was built by this repository's release workflow**, with the [GitHub CLI](https://cli.github.com):
   ```sh
   gh attestation verify launcher.exe --repo JDevWebb/5th-echelon-enhanced
   ```
4. Each release's notes link a [VirusTotal](https://www.virustotal.com) scan of every file.

## Windows "protected your PC"

If Windows SmartScreen shows *"Windows protected your PC"* when you run `launcher.exe`, choose **More info** › **Run anyway**. It appears because the file is new and unsigned.

## If your antivirus quarantined it

You'll notice: `launcher.exe` vanishes, the Status card says **Install 5th Echelon** or **Reinstall 5th Echelon** again after you'd installed it, or the game won't start at all (Windows error `0xC0000135`).

1. **Restore it:** Windows Security › Virus & threat protection › **Protection history**. Open the detection, then **Actions** › **Restore** (or **Allow on device**).
2. **Exclude just these two folders**, so it isn't removed again:
   - the folder with `launcher.exe`;
   - the game's `src\SYSTEM` folder, where `uplay_r1_loader.dll` lives (**Settings › Game** in the launcher shows it).

   Use Windows Security › Virus & threat protection › Manage settings › **Exclusions** › Add an exclusion › Folder. Or, in an administrator PowerShell, with your own paths:
   ```powershell
   Add-MpPreference -ExclusionPath "C:\Games\5th-Echelon"
   Add-MpPreference -ExclusionPath "C:\Program Files (x86)\Steam\steamapps\common\Splinter Cell Blacklist\src\SYSTEM"
   ```
3. **Press Fix everything** in the launcher if the DLL was removed; it installs it again.
4. **Report the false positive** to your antivirus, so it's cleared for everyone (usually within days): [Microsoft](https://www.microsoft.com/wdsi/filesubmission), [Avast/AVG](https://www.avast.com/false-positive-file-form.php), [Bitdefender](https://www.bitdefender.com/submit/), [Kaspersky](https://opentip.kaspersky.com/), [ESET](https://support.eset.com/en/kb141), [Norton](https://submit.norton.com/).

**Don't turn your antivirus off.** The two exclusions are all it needs.

## Other antivirus programs

The idea is the same in every program: restore the file from quarantine, and add the two folders as exclusions (sometimes called *exceptions* or *trusted folders*).
