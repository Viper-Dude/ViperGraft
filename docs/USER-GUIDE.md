# ViperGraft 1.0 user guide

## 1. Licence in short

ViperGraft is freeware with restrictions. You may use it free of charge for private, non-commercial purposes, on any number of your own devices.
Commercial or professional use, also by one person on one computer, and any redistribution need written permission from Viper-Dude in
advance. You use ViperGraft **at your own risk**, as far as the law allows. Users are responsible for protecting their data. Backing up important data is strongly recommended.
The complete terms are in `LICENSE.txt` in every package, and they count, not this summary.

## 2. Check the file before you start it

The packages are **not digitally signed**, so neither Windows nor Linux can confirm who made them. Compare the checksum first. It shows whether
your file is exactly the one in the list `SHA256SUMS.txt`, complete and unchanged.

**Windows:** open PowerShell in the folder with the file, and compare the result with the line in `SHA256SUMS.txt`. Capital and small letters do
not matter.

```powershell
Get-FileHash .\ViperGraft-1.0.0-beta.1-win-x64-setup.exe
```

**Linux:** put `SHA256SUMS.txt` in the same folder. The line of your file must end with `OK`.

```sh
sha256sum --check --ignore-missing SHA256SUMS.txt
```

**If the values differ, do not start the file.** Delete it and get it again from the place where Viper-Dude offers it. The checksum cannot help when
somebody has replaced both the file and the list, so use only that place.

### Warnings of Windows

Because the packages are not signed, expect these. The exact words can differ:

- **SmartScreen:** "Windows protected your PC". Under "More info" it shows the name of the file and "Unknown publisher".
- **User Account Control (UAC):** a question with "Publisher: Unknown", when you install or remove ViperGraft for all users.
- **Smart App Control**, if it is on, can block ViperGraft without a way to continue. Then you cannot use ViperGraft on that computer.

Continue only if the checksum is right and you have started the file yourself. **Never turn off or weaken SmartScreen, Smart App Control, Microsoft
Defender or UAC for ViperGraft.** If your virus scanner reports the file, do not start it.

## 3. Install and remove

ViperGraft needs a 64-bit PC (x64) with Windows 10 22H2, Windows 11 or Linux with kernel 5.8 or newer. It was tested on Windows 11 and on Ubuntu in
WSL2; the others are expected to work. Close ViperGraft before you install a new version or remove it.

### Windows: first install .NET from Microsoft

On Windows, ViperGraft needs the **.NET 10 Runtime (x64)**. It is free, and ViperGraft does not contain it or download it. You install it once, and other
programs can use it too. On Linux, the packages of ViperGraft bring their own .NET, so there is nothing to install.

1. Open `https://dotnet.microsoft.com/download/dotnet/10.0` in your browser. This is the page of Microsoft. Use no other source.
2. Find ".NET Runtime" there. In the row "Windows", choose "x64" under "Installers", not under "Binaries". You do not need the SDK.
3. Start the downloaded file. When Windows asks, it must show "Verified publisher: .NET", the name that Microsoft uses for it. You normally need an administrator for this.

If you use WinGet, the package manager of Windows, this command in PowerShell does the same:

```powershell
winget install --id Microsoft.DotNet.Runtime.10 --exact
```

To check it, open PowerShell again and run the next command. The list must contain `Microsoft.NETCore.App` with a version 10.0:

```powershell
dotnet --list-runtimes
```

If .NET is missing, ViperGraft does not start, and Windows shows "You must install .NET Desktop Runtime to run this application". That larger package
contains the .NET Runtime, so either of the two works. **Keep .NET up to date:** its updates close security holes. Microsoft Update installs them when
"Receive updates for other Microsoft products" is on, in the Windows settings under Windows Update, Advanced options.

### Windows: ViperGraft


**Windows, installer.** Start `ViperGraft-1.0.0-beta.1-win-x64-setup.exe`, choose for whom, and accept the licence. If .NET is missing, it shows the
steps above and a button for the page of Microsoft.

| | For all users | For you only |
|---|---|---|
| Administrator needed | yes | no |
| Folder | `C:\Program Files\ViperGraft` | `%LOCALAPPDATA%\Programs\ViperGraft` |

Both add the menu of File Explorer. To remove ViperGraft, use the list of installed apps in the Windows settings. .NET stays, because
other programs can need it.

**Windows, portable.** Unpack `ViperGraft-1.0.0-beta.1-win-x64-portable.zip` and start `ViperGraft.exe`. If you have added its menu, remove the menu
on the Settings page *before* you move or delete the folder.

### Linux

**For all users.** The menu of the file manager is not added. Each user can add it on the Settings page, and should remove it there before the
package is removed.

```sh
sudo apt install ./vipergraft_1.0.0-beta.1_amd64.deb
sudo apt remove vipergraft
```

**For one user,** without administrator rights:

```sh
tar -xzf ViperGraft-1.0.0-beta.1-linux-x64.tar.gz
./ViperGraft-1.0.0-beta.1-linux-x64/install.sh
~/.local/share/ViperGraft/install.sh --uninstall
```

The last line removes it again.

### After removing ViperGraft

Your links keep working, and their targets and all moved files stay where they are. Your settings and history stay
too (section 8), because an undo or a recovery needs them.

## 4. Which link do I need?

A link is a second way to a file or folder. It is not a copy: a change through the link changes the original.

| Type | For | Good to know |
|---|---|---|
| Symbolic link | files and folders, also on another drive | Breaks when the target is moved or deleted. On Windows it needs a permission (section 7). |
| Junction | folders on this computer, Windows only | Works like a symbolic link and needs no permission. |
| Hard link | files on the same drive | A second name of the same file. The content remains until the last name is deleted. |

Drives with FAT or exFAT, such as many USB sticks, support no links. ViperGraft says so in the preview.

## 5. Create, copy and move

Open **Create**:

1. **Source:** the file or folder that you have now. Choose it with "File…" or "Folder…", or drop it there.
2. **Destination folder:** where the new link, the copy or the moved source will be. You can change the name that it gets there.
3. **What do you want to do?** Select an operation: move the source and leave a link, create a link, or make a Smart Copy. Nothing is selected for you, and
   after each finished operation you select again. The text below the list explains what you have selected.
4. Read the **Preview**. **Warnings** come first. Then a short summary shows the operation, the source, the destination, a kept backup, and what happens to the
   content and the disk space. **Notes** are for your information. **Technical details** has the steps and opens with a click. When the operation is not possible,
   the row below the page says so, and the preview says why.
5. Choose **Start**. If something has changed since the preview, nothing is started and you get a new one.

**An example:** a game on `C:` needs too much space. Choose its folder as the source, a folder on `D:` as the destination, and "Move and leave a junction".
The game is then on `D:`, and a junction in the old place leads to it. Close the game and its launcher first.

- **Smart Copy** keeps links inside the source as links. Those that lead to a place inside the source lead to the same place inside the copy.
- **Smart Move** is a Smart Copy with "Delete original after successful copy and verification". The content is then only at the new place, and **no link stays** at the old one.
  Shortcuts, programs and links that ViperGraft does not know will not find it there any more. When programs must still find it, move it and leave a link instead.
  Within one drive it is a simple move. When links inside the source would break, ViperGraft makes a corrected copy first, and the preview says so.
  The preview names the links of your Manage page that will break. ViperGraft does not change them, and you can repair them there afterwards.
  When some data would not be in the copy, a Smart Move is not possible. Use a normal Smart Copy then. A Smart Move has no "Undo move…" in the history.
- **Move & Link** to another drive copies everything, reads it back, compares it, creates the link, and only then deletes the original. With "Keep the
  original as a backup beside the link", the original stays under another name.
- **Relative path** is an option of symbolic links. The link then still works when link and target move together.
- **Cancel** stops the work and undoes it. Once the original is being deleted, the move is complete and cannot be cancelled.
- An existing file or folder is never replaced. Choose another name instead.
- Many small files take long, because each one is stored, read back and compared before the next.
- Some properties cannot be kept on every drive. The preview and the result name them.

**The result** of a Smart Copy or a move shows what was really copied, how long it took, and the average speed. The time is that of the whole operation, with all checks. The
speed is only that of copying, and it is left out when copying took less than a second. A move within one drive copies nothing, so it has no speed.

## 6. Manage links, history and interrupted work

**Manage** lists the links that you have made with ViperGraft. "Choose a folder to search…" finds links that already exist.

| Status | Meaning |
|---|---|
| Valid | The link leads to an existing file or folder. |
| Broken | The target does not exist any more. |
| Unavailable | The target cannot be checked now, for example because a drive is not connected. |

- **Remove link…** removes only the link, never the file or folder to which it leads. For a hard link it removes one name, and only when the file
  has another one.
- At the top, **Backups** lists the originals that ViperGraft has kept, with their state. **Open folder location** shows one in your file manager. ViperGraft never
  deletes or restores them. For one that is **Not found**, **Remove from the list** removes only the entry. A drive that is not connected can
  make a backup appear as not found. Backups made with an earlier version are not listed.
- For a link that works, **Change target** is closed until you click it.
- **Change target…** makes the link lead to another place. For a link that does not work, the button is called **Repair link…**. For a hard link,
  which is one file with several names, the file that has the name now is kept beside it as a backup.
- **Remove from the list** changes only the list. The link stays.

**History** shows what ViperGraft has done. **Undo move…** puts a moved file or folder back and removes the link. ViperGraft first checks whether that is
still safe. It is not available for a Smart Move, which leaves no link. **Clear history…** changes no files, but you cannot undo those moves from there any more.

**If the computer was turned off during an operation,** ViperGraft asks at its next start and changes nothing until you decide. On the History page you
can choose, when it is still possible:

- **Finish it…** completes the operation. For a Smart Move, the rest of the original is deleted only when all of it is identical in the copy. Otherwise nothing is deleted.
- **Roll it back…** restores the state before it.
- **Leave as it is…** closes it without a change. ViperGraft will not offer the other two again.

Do not move or delete the files of an interrupted operation before you have decided, and connect the drives that it used.

## 7. Symbolic links on Windows

Windows does not let normal accounts create symbolic links. You have these choices:

- Use a **junction** for a folder or a **hard link** for a file. They need no permission.
- Turn on **Developer Mode** in the Windows settings. You need an administrator for this. All programs of every account on the computer can then create
  symbolic links, not only ViperGraft.

If ViperGraft cannot create a symbolic link, it changes nothing and explains these choices. ViperGraft never asks for administrator rights while it runs.

## 8. File manager menu, settings and privacy

| Command | What it does |
|---|---|
| Pick Link Source | Remembers this file or folder. No window opens. |
| Drop As… | Opens a small window that links, copies or moves what you picked into this folder. |
| Inspect Link | Shows where a link leads and whether it works. |
| Open in ViperGraft | Opens the Create page with this source. |

- **Windows 11:** right-click, "Show more options", "ViperGraft". The menu is not shown when several entries are selected. In the empty space of an
  open folder it has Drop As… and Open in ViperGraft for that folder.
- **Files (Nautilus):** right-click, "Scripts", "ViperGraft". **Dolphin:** right-click, "ViperGraft".

On the **Settings** page you add or remove this menu, and choose the language, a light or dark theme and the size of the text and controls. If ViperGraft was installed for all users, you turn the menu
off and on for your own user account only.

**Language.** ViperGraft has English, Finnish, French, German, Italian, Norwegian (Bokmål), Polish, Portuguese (Brazil), Spanish and Swedish. It uses the language of your system when it has it, otherwise English. Another choice applies at once. The menu that you have added
for your own user account changes with it. The installation always adds the menu in English, also when you install a new version. ViperGraft gives your own menu
your language when you open its main window the next time. A menu for all users stays in English. This guide and the licences are only available in English.

**UI scale.** On the Settings page, under Appearance, you can make everything in ViperGraft larger, from 100% to 150%. It applies at once, also to dialogs,
lists and menus, and comes on top of the scale of your display. "Reset to default" goes back to 100%. On a small screen, a large scale leaves less room, and you
scroll to see the rest.

The **Help & About** page shows this guide, the version, the contact address of Viper-Dude and all licences. It needs no internet connection.

**Keys:** F1 opens Help & About, and Ctrl+1 to Ctrl+5 open the five pages.

**Privacy.** ViperGraft needs no account and no internet connection, and never looks for updates. It has no function that sends data about you or your
use to Viper-Dude or anybody else. But a link can lead to another computer. Checking such
a link contacts that computer, as opening it in a file manager does. This happens when you open the Manage page, which checks all links in the
list, and when you add, check, create or use such a link.

If ViperGraft crashes, Windows can make an error report, as for other programs, and .NET adds details of the crash to it. Whether Windows sends such
reports to Microsoft depends on your Windows settings, not on ViperGraft.

ViperGraft keeps its settings, list, history and records of interrupted work only on your computer: in `%LOCALAPPDATA%\ViperGraft` on Windows, and in
`~/.local/state/vipergraft` on Linux. They contain the paths of your files. You can delete this folder after removing ViperGraft. Moves can then
not be undone, and interrupted work cannot be recovered.

## 9. When something does not work

| Problem | What to do |
|---|---|
| ViperGraft does not start on Windows and a message asks for .NET | Install the .NET 10 Runtime from Microsoft: section 3 |
| "Start" is not available | Select an operation first. If it is not possible, the preview says why, for example that the name is taken or the drive has not enough space. |
| A symbolic link is refused on Windows | Section 7 |
| A file is in use | Close the program that uses it, and try again. |
| Access is denied | See below. |
| A move or copy is refused because of a system folder | ViperGraft protects the folders of the system. Choose a folder of your own. |
| Checking a link takes long | It leads to a server or drive that does not answer. |
| The menu is missing or starts another copy | Settings page, "Add" |
| The installation says that ViperGraft is still open | Close it for every signed-in user. It is never closed for you, because it could be moving files. |

### Access is denied

The system does not say why it denies access. Check these causes: a file is open in another program, you have no rights to the file or folder, it is a protected system folder, or something is read-only.

On Windows, a change inside a protected folder such as `C:\Program Files` can need administrator rights. ViperGraft then shows the button "Restart as administrator" beside its advice. Windows asks
for your permission, and ViperGraft opens again with these rights. It opens empty: it does not repeat, finish or undo anything by itself. If you refuse, the window stays as it is.

The button is missing when your account is not an administrator, when ViperGraft already has these rights, while an operation is running, and when other programs of your account can change the files
of ViperGraft, as with a portable copy or an installation for one user in your own folders. You can then close ViperGraft, right-click it and choose "Run as administrator".

Use these rights only when it is necessary, and start ViperGraft normally again afterwards:

- Windows then no longer stops a wrong choice, so read the preview with care.
- Other programs of your account can bring their own code into a .NET program, for example with environment variables. That code would then have administrator rights too.
- New files and links can belong to the administrators, so that you cannot change them later without these rights.
- If Windows asks for the password of another account, ViperGraft uses the settings, list and history of that account. You will not find the work in your own history.

ViperGraft never makes itself start as administrator every time. To set this yourself, right-click the shortcut of ViperGraft, choose "Properties", "Shortcut", "Advanced" and turn on "Run as
administrator". The cost: File Explorer can then no longer drop files into the window of ViperGraft.

For anything else, write to Viper-Dude: `viperdude68@gmail.com`. Please include the version and the line "Runs with" from the Help & About page. Look at the
text before you send it: messages of ViperGraft can contain the names of your files.

## 10. Known limits

- ViperGraft checks its work, but a backup is still necessary: a disk can fail later, and other programs can change files at the same time.
- A copied link gets a new date. On Linux, a copied file also gets a new creation time.
- Linux names that are not valid UTF-8 are refused.
- Other computers' network drives, FAT and exFAT drives, and Linux network filesystems were not tested with real devices.
- After a power failure of a *server* just after a move to its share, new names could be missing there.
- Names with letters of different alphabets that look the same cannot be told apart. Invisible characters are shown as `�`.
