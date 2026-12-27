# ViperGraft 1.0.0-beta.1 release notes

The first public version of ViperGraft, a link manager for Windows and Linux by Viper-Dude.

**This is a beta.** It is meant for trying out and reporting problems. Keep a backup of important data before you use it. Report bugs and ideas at
<https://github.com/Viper-Dude/ViperGraft/issues>.

## What it can do

- Create, check, repair and remove symbolic links, junctions (Windows) and hard links
- Smart Copy: copy a file or folder together with its links, and optionally delete the original after the copy is verified
- Move & Link: move a file or folder, also to another drive, and leave a link in its old place. A move can be undone.
- Show a preview before every operation, and never replace an existing file or folder
- Find links that already exist, and show which are broken
- Finish or roll back an operation that was interrupted, for example by a power failure
- A menu in File Explorer, Files (Nautilus) and Dolphin
- Light and dark theme, and a UI scale from 100 to 150 %
- Ten languages: English, Norsk bokmål, Svenska, Suomi, Deutsch, Français, Español, Italiano, Polski and Português (Brasil). The user guide is in English.
- A Help & About page with the user guide, the version, the contact and all licences, which needs no internet connection

## Packages

| File | For |
|---|---|
| `ViperGraft-1.0.0-beta.1-win-x64-setup.exe` | Windows, for all users or for one user |
| `ViperGraft-1.0.0-beta.1-win-x64-portable.zip` | Windows, without installation |
| `vipergraft_1.0.0-beta.1_amd64.deb` | Ubuntu, Debian and similar, for all users |
| `ViperGraft-1.0.0-beta.1-linux-x64.tar.gz` | Linux, for one user |

The packages are **not digitally signed**. Compare the checksum with `SHA256SUMS.txt` before you start a file, and do not start it when the values differ. Expect
"Windows protected your PC" from SmartScreen and "Publisher: Unknown" from Windows. The user guide, section 2, explains both. Never turn off a
protection of Windows for ViperGraft.

## Antivirus notice

At the time of release, the Windows installer was flagged by 1 out of 60 security engines on VirusTotal (SecureAge). This is a suspected false positive, but has not been independently confirmed.

## .NET on Windows

**On Windows, ViperGraft also needs the .NET 10 Runtime (x64)**, which is free. Get it only from Microsoft:
<https://dotnet.microsoft.com/download/dotnet/10.0>, ".NET Runtime", row "Windows", "x64" under "Installers". The user guide, section 3, has the steps. The Linux packages bring their own .NET.
ViperGraft neither contains nor downloads it. Without it, ViperGraft does not start, and a message of Windows says so.

## Systems

- Tested: Windows 11 x64, and Ubuntu in WSL2 x64 with Nautilus 50.2.2 and Dolphin 25.12.3
- Expected, not tested: Windows 10 22H2, other Linux distributions with kernel 5.8 or newer, Wayland
- Not supported: ARM, 32-bit systems, macOS

## Testing

- The last complete automated run, on Windows 11 and on Ubuntu in WSL2 (27 December 2026), passed with no failures. Some tests are skipped by design: those of the other system,
  those of the built packages at that time, and long-running tests.
- Changes made after that run (wording and colours of warnings, the list of backups, the version number) were checked only with targeted tests of the affected parts,
  not with a new complete run.
- The translations were reviewed by the developer.

## Known limits

- Not yet checked on a real Linux desktop, and the `.deb` has not been installed with `apt`.
- The Windows installer was checked by hand only with earlier, unpublished builds in a Windows 11 test VM, not with this build.
- "Restart as administrator" was not tried through a real Windows prompt.
- Symbolic links on Windows need Developer Mode. Junctions for folders and hard links for files do not.
- Many small files take long, because each one is stored, read back and compared.
- Drives with FAT or exFAT support no links.
- In Windows 11, the menu is under "Show more options".
- Real power loss, drives that are unplugged during the work, and network drives of another computer were not tested with real devices.

More limits are in the user guide, section 10.

## Licence

ViperGraft is freeware with restrictions. Private, non-commercial use is free of charge. Commercial or professional use and any redistribution need written
permission from Viper-Dude in advance. You use ViperGraft at your own risk, as far as the law allows. Users are responsible for protecting their data. Backing up important data is strongly recommended.
The complete terms are in `LICENSE.txt` in every package, and the licences of the components of other authors
in `THIRD-PARTY-NOTICES.txt`. The .NET Runtime for Windows comes from Microsoft under the licence of Microsoft.

Contact: Viper-Dude, <viperdude68@gmail.com>
