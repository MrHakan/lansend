# LANSEND

Fast file sharing between Windows PCs on the same local network: right-click a file, choose **Send to → LANSEND**, pick a computer, and the file is copied straight into that PC's `Documents\LANSEND` folder over SMB. The receiving PC does not need to run LANSEND.

![Windows](https://img.shields.io/badge/windows-10%20%7C%2011-0078D4?style=for-the-badge&logo=windows&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-8%20WinForms-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue?style=for-the-badge)](LICENSE)

The app interface is in Turkish; English translations of the buttons are given below.
A Turkish guide is in [LANSEND/README.md](LANSEND/README.md).

## Features

- **Explorer integration**: a `Send to → LANSEND` shortcut is created automatically when the app starts
- **Network scan** (*Ağı tara*): finds devices on your local IPv4 networks using the ARP table, ping and quick TCP probes on common ports (445 SMB, 139, 135, 3389, 80, 443, 22, 53, 631, 62078), then resolves names via DNS
- Lists every online device and marks the ones that are ready for direct SMB transfer
- **Add by IP** (*IP ile ekle*): add a device by IP address or computer name, with an optional Windows user name
- **Make this PC a receiver** (*Bu PC'yi alıcı yap*): one-click receiver setup on the current PC
- Safe copying: files are written as temporary `.part` files and renamed when complete; existing files are never overwritten (`name (1).ext`, `name (2).ext`, ...)
- Tries your current Windows credentials first and asks for SMB credentials only if access is denied; passwords are never saved
- Single instance: later *Send to* calls pass their file paths to the running app through a named pipe
- Device profiles are stored in `%APPDATA%\LANSEND\devices.json` (no passwords)

## Requirements

- Windows 10 or 11 on every PC
- Sender and receivers on the same trusted, private LAN
- Administrator rights once on each receiving PC

## Download

There is no GitHub release yet. Every push to `main` builds the `LANSEND-win-x64` artifact
(a self-contained single-file `LANSEND.exe` plus the `Scripts` folder) in the
[.NET Windows build](https://github.com/MrHakan/lansend/actions/workflows/dotnet.yml) workflow.
You must be signed in to GitHub to download it, and artifacts expire after 90 days.
Otherwise, build it from source (below).

## Setup

### 1. On every PC that should receive files (once)

From an elevated PowerShell, in the folder that contains `Scripts`:

```powershell
Set-ExecutionPolicy -Scope Process Bypass
.\Scripts\Enable-DirectTarget.ps1
```

Or open LANSEND on that PC and click **Bu PC'yi alıcı yap** (*Make this PC a receiver*). This:

- creates `%USERPROFILE%\Documents\LANSEND`
- shares it as `\\<PC>\LANSEND` with change access for the current user
- adds the inbound firewall rule "LANSEND Direct SMB" for TCP 445 on the **Private** profile only

### 2. On the sending PC

Run `LANSEND.exe`, or install it so it also starts with Windows:

```powershell
Set-ExecutionPolicy -Scope Process Bypass
.\Scripts\Install-LANSEND.ps1 -AppPath .\LANSEND.exe
```

The install script creates `SendTo\LANSEND.lnk` and a shortcut in your Startup folder.
`Scripts\Uninstall-LANSEND.ps1` removes both shortcuts; it does not remove the receiver share or
the "LANSEND Direct SMB" firewall rule.

## Usage

1. In File Explorer, right-click one or more files or folders and choose **Send to → LANSEND**.
2. Click **Ağı tara** (*Scan network*) or pick a saved device.
3. Select the target and click **Seçili cihaza gönder** (*Send to the selected device*).
4. The files appear in the target's `Documents\LANSEND` folder.

## Build from source

Requirements: Windows and the [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0).

```powershell
git clone https://github.com/MrHakan/lansend.git
cd lansend
dotnet restore .\LANSEND.sln
dotnet build .\LANSEND.sln -c Release
dotnet publish .\LANSEND\LANSEND.csproj -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -o .\publish
```

`LANSEND\Build-LANSEND.ps1` produces the same single-file `LANSEND.exe` together with the setup scripts.

## Network notes

- Subnets with more than 512 hosts are scanned only around the sender's own `/24`, and a scan covers at most 1,024 hosts, to keep discovery fast.
- Transfers go directly to the receiver's `LANSEND` share. There is no cloud relay and no LANSEND service on the receiver.
- Allowing TCP 445 exposes Windows file sharing to the private network. Use LANSEND only on networks you trust.

## License

GPL-3.0. See [LICENSE](LICENSE).
