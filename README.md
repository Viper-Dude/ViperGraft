# ViperGraft

A link manager for Windows and Linux by Viper-Dude. ViperGraft creates, checks, repairs and removes links between files and folders, and can
move data to another place while the old path keeps working.

**[Download](https://github.com/Viper-Dude/ViperGraft/releases)** · **[Report a bug or suggest a feature](https://github.com/Viper-Dude/ViperGraft/issues)**

> **Beta software.** 1.0.0-beta.1 is the first public version. Keep a backup of important data, and read the
> [release notes](docs/RELEASE-NOTES.md) for what has not been tested yet.

<img src="docs/screenshots/create.png" width="700" alt="The Create page of ViperGraft with the list of operations">

## Features

- Symbolic links, hard links and junctions (Windows), with a preview before anything changes
- **Smart Copy:** copies files and folders together with their links, and can delete the original after the copy is verified
- **Move & Link:** moves a file or folder, also to another drive, leaves a link in the old place, and can be undone
- Finds existing links and shows which are broken
- History, and recovery of interrupted operations
- Menus in File Explorer, Files (Nautilus) and Dolphin
- Built-in user guide, light and dark theme; works without an internet connection

ViperGraft never replaces an existing file or folder. You still use it **at your own risk**.

## Platforms

| System | Status |
|---|---|
| Windows 11 x64 | Tested |
| Ubuntu in WSL2 x64 | Tested |
| Windows 10 22H2, other Linux distributions (kernel 5.8 or newer) | Expected to work, not tested |

ARM, 32-bit systems and macOS are not supported.

## Languages

English, Norsk bokmål, Svenska, Suomi, Deutsch, Français, Español, Italiano, Polski and Português (Brasil). The user guide is in English.

## Installation

Download one package and `SHA256SUMS.txt` from [Releases](https://github.com/Viper-Dude/ViperGraft/releases).

| Package | For |
|---|---|
| `ViperGraft-1.0.0-beta.1-win-x64-setup.exe` | Windows installer |
| `ViperGraft-1.0.0-beta.1-win-x64-portable.zip` | Windows, without installation |
| `vipergraft_1.0.0-beta.1_amd64.deb` | Ubuntu, Debian and similar |
| `ViperGraft-1.0.0-beta.1-linux-x64.tar.gz` | Linux, for one user |

- **Windows needs the [.NET 10 Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/10.0)** from Microsoft. The Linux packages include .NET.
- The packages are **not digitally signed**. Check the checksum first. Windows will warn about an unknown publisher.

The [user guide](docs/USER-GUIDE.md) has the steps for each package.

## Contact & Support

For questions, feedback or help, join our [Discord server](https://discord.gg/5dsF3UshRR) and head over to the ViperGraft category.

Please use [GitHub Issues](https://github.com/Viper-Dude/ViperGraft/issues) to report bugs or suggest new features. For a bug, include:

- your operating system
- the ViperGraft version (Help & About page)
- the steps to reproduce it
- the relevant error messages (they can contain file names, so check before you post)

## License

ViperGraft is **freeware with restrictions**: free for private, non-commercial use. Commercial or professional use and any redistribution need
written permission from Viper-Dude. See [LICENSE.txt](LICENSE.txt), which counts over this summary. Third-party components keep their own
licences: [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
