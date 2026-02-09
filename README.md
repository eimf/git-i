# Git for Windows - Offline Installers

This repository contains Git for Windows installers for offline installation at work.

## Using winget tool

Install winget tool if you don't already have it, then type this command in command prompt or Powershell.
```sh
winget install --id Git.Git -e --source winget
```

## Files Included

- **Git-2.53.0-64-bit.exe** - Full installer with Git Bash, Git GUI, and integration
- **PortableGit-2.53.0-64-bit.7z.exe** - Portable version (extract and run, no admin rights needed)

## Installation Instructions

### Full Installer (Recommended)
1. Download `Git-2.53.0-64-bit.exe`
2. Run the installer
3. Follow the setup wizard (completely offline, no downloads)
4. Git will be installed to `C:\Program Files\Git` by default

### Portable Version
1. Download `PortableGit-2.53.0-64-bit.7z.exe`
2. Run it to extract (or use 7-Zip if available)
3. Place extracted folder anywhere (e.g., `C:\PortableGit`)
4. Run `git-bash.exe` from the extracted folder

## Version
Git version: **2.53.0** (64-bit)

## License
Git is distributed under the GNU General Public License version 2.0
