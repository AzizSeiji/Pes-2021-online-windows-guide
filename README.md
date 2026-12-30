
# PES 2021 Online Server – Windows 11 (WSL2 + Radmin VPN)

Host your own **PES 2021 Online Server** on Windows 11 using Ubuntu (WSL2) and Radmin VPN.

This guide explains how to install the server, configure networking, keep server data inside a dedicated Windows folder, and play online with friends over a private Radmin VPN network.

> **Note:** This is an independent Windows/WSL2 installation guide for the original Linux server project.

## Table of Contents

- [Requirements](#requirements)
- [Part 1: Install Ubuntu and the Server](#part-1-install-ubuntu-and-the-server)
- [Part 2: Configure Radmin VPN and Windows Firewall](#part-2-configure-radmin-vpn-and-windows-firewall)
- [Part 3: Configure Server Storage and Create a Launcher](#part-3-configure-server-storage-and-create-a-launcher)
- [Part 4: Download the Mod and Play](#part-4-download-the-mod-and-play)
- [Part 5: Backup and Restore](#part-5-backup-and-restore)
- [Troubleshooting](#troubleshooting)
- [Security and Privacy](#security-and-privacy)
- [Credits and Acknowledgements](#credits-and-acknowledgements)
- [Disclaimer](#disclaimer)

---

## Requirements

Before starting, make sure you have:

- Windows 11 (64-bit).
- An internet connection.
- Ubuntu installed through WSL2.
- Radmin VPN installed on the host PC and all participating PCs.
- A legitimate PC copy of eFootball PES 2021.
- Administrator access to Windows for firewall configuration.

**Software downloads:**

- [Ubuntu / WSL2](https://learn.microsoft.com/en-us/windows/wsl/install)
- [Radmin VPN](https://www.radmin-vpn.com/)
- [PES 2021 Online Server – Original Repository](https://github.com/AzrakHQ/pes2021-online-server)

---

## Part 1: Install Ubuntu and the Server

### 1. Install Ubuntu on Windows

1. Open **PowerShell as Administrator**.
2. Run:

   ```powershell
   wsl --install -d Ubuntu
   ```

3. Restart your PC if prompted.
4. Open **Ubuntu** from the Start menu.
5. Create your Linux username and password.

### 2. Verify WSL2

Inside PowerShell, run:

```powershell
wsl --list --verbose
```

Make sure Ubuntu is using WSL version 2.

If it shows version 1, run:

```powershell
wsl --set-version Ubuntu 2
```

### 3. Install the PES 2021 Server

Open the Ubuntu terminal and run:

```bash
curl -fsSL https://raw.githubusercontent.com/AzrakHQ/pes2021-online-server/main/run.sh | sh
```

This downloads and installs the original server application.

The server normally installs as a background service and starts automatically.

**Important:** We will configure a dedicated Windows data directory in Part 3. If you have already installed the server using its default data directory, your existing database and identity will not automatically move to the new directory.

---

## Part 2: Configure Radmin VPN and Windows Firewall

### 1. Set Up Radmin VPN

1. Install and open Radmin VPN.
2. Create a new network or join an existing network.
3. Share the network name and password with your friends.
4. Make sure everyone is connected to the same network.
5. Copy the host PC's Radmin VPN IP address.

Example:

```text
26.x.x.x
```

You will use this address when configuring the server.

### 2. Enable WSL2 Mirrored Networking

Open **PowerShell as Administrator** and execute:

```powershell
# Enable WSL2 mirrored networking
Set-Content -Path "$env:USERPROFILE\.wslconfig" -Value "[wsl2]`nnetworkingMode=mirrored`n`n[experimental]`nhostAddressLoopback=true" -Encoding ASCII

# Allow inbound connections to WSL2
Set-NetFirewallHyperVVMSetting -Name '{40E0AC32-46A5-438A-A0B2-2B479E8F2E90}' -DefaultInboundAction Allow
```

### 3. Open the Required Windows Firewall Ports

Run the following commands in the same elevated PowerShell window:

**TCP ports:**

```powershell
New-NetFirewallRule -DisplayName "PES 2021 Server TCP" -Direction Inbound -LocalPort 80,443,8080,10000,5349 -Protocol TCP -Action Allow
```

**UDP ports:**

```powershell
New-NetFirewallRule -DisplayName "PES 2021 Server UDP" -Direction Inbound -LocalPort 3478,5350,7600,49160-49179 -Protocol UDP -Action Allow
```

These ports cover the server's web interface, game connections, STUN, and built-in TURN relay.

### 4. Restart WSL2

Apply the networking changes:

```powershell
wsl --shutdown
```

Open Ubuntu again when the command finishes.

---

## Part 3: Configure Server Storage and Create a Launcher

This section configures the server to store its identity, database, configuration, logs, and backups inside a dedicated Windows folder.

### 1. Create a Dedicated Server Folder

Create the following folder on Windows:

```text
C:\PES2021-Server
```

WSL2 can access this folder using:

```text
/mnt/c/PES2021-Server
```

### 2. Configure the Server Data Directory

Open Ubuntu and execute the following command.

Replace `26.x.x.x` with your actual Radmin VPN IP address.

```bash
curl -fsSL https://raw.githubusercontent.com/AzrakHQ/pes2021-online-server/main/run.sh | PUBLIC_IP=26.x.x.x sh -s -- --data /mnt/c/PES2021-Server
```

This configures:

- **Server identity:** Stored in the dedicated data directory.
- **Player database:** Stored in the same directory.
- **Server configuration:** Stored in the same directory.
- **Backups:** Stored in the same directory.
- **Server logs:** Stored in the same directory.

The `--data` option configures the actual application data directory, rather than simply changing the working directory.

`PUBLIC_IP` tells the server which address to advertise to players.

**Important:** Run this configuration once. Subsequent launches should use the launcher below rather than reinstalling the server.

If you previously installed the server using its default data directory, this configuration creates a separate data directory. Back up your old data before switching.

### 3. Create a One-Click Launcher

Inside `C:\PES2021-Server`:

1. Right-click → **New** → **Text Document**.
2. Open the document.
3. Paste the following code:

```bat
@echo off
title PES 2021 Online Server - Radmin VPN

echo ==========================================
echo       PES 2021 ONLINE SERVER
echo ==========================================
echo.
echo Starting server console...
echo.

wsl -d Ubuntu -e bash -lc "pes2021-server"

echo.
echo Server console closed.
pause
```

### 4. Save the Launcher

1. Click **File → Save As**.
2. Set Save as type to **All Files (*.*)**.
3. Save it as:

```text
Start PES 2021 Server.bat
```

Your folder should now look like this:

```text
C:\PES2021-Server\
    Start PES 2021 Server.bat
    admin_password
    identity.key
    server.log
    ...
```

The exact files and subdirectories are created by the server. The launcher itself does not create or relocate them.

### 5. Start the Server

Double-click:

```text
Start PES 2021 Server.bat
```

This opens the server's live console.

The installed server runs as a background service. Closing the console viewer does not necessarily stop the server.

To stop the server, run inside Ubuntu:

```bash
pes2021-server stop
```

To view the live console again:

```bash
pes2021-server
```

---

## Part 4: Download the Mod and Play

### 1. Open Your Server's Radmin Page

Open your browser and enter:

```text
http://26.x.x.x:8080
```

Replace `26.x.x.x` with the host's actual Radmin VPN IP address.

### 2. Download the Mod

Click:

**Download the mod**

The server will provide the customized `dinput8.dll` file.

### 3. Install the Mod

Place `dinput8.dll` directly inside your PES 2021 installation folder, next to:

```text
PES2021.exe
```

Make sure the file is named exactly:

```text
dinput8.dll
```

Do not rename it or place it inside another folder.

### 4. Share the Mod With Friends

Share your server's Radmin address:

```text
http://26.x.x.x:8080
```

Your friends must:

1. Join the same Radmin VPN network.
2. Open the server address in their browsers.
3. Download `dinput8.dll`.
4. Place it next to their own `PES2021.exe`.

**Important:** Each server provides its own customized mod file. Players should download the file from the server they intend to join.

### 5. Manage Your Server

Open the administration panel:

```text
http://localhost:8080/admin
```

The admin panel provides access to:

- Online players.
- Live matches.
- Match history and results.
- Leagues and seasons.
- Friendly Match Lobbies.
- Online tournaments and cups.
- Match replays.
- Player management.
- Server backups.
- Server updates.
- Game data and Live Updates.
- Optional Discord notifications.

The admin panel requires authentication.

### 6. Start Playing

1. Launch **PES 2021**.
2. Select **eFootball**.
3. Select **Quick Match** or **Friendly Match Lobby**.
4. Enter your player name when prompted.
5. Invite your friends and start playing!

---

## Part 5: Backup and Restore

Your server data contains important information, including player profiles, match results, and server identity.

It is recommended to keep an additional backup outside the server folder.

### 1. Automatic Backups

The server supports automatic daily database backups and keeps the latest seven backups by default.

### 2. Create a Manual Backup

1. Open:

   ```text
   http://localhost:8080/admin
   ```

2. Navigate to:

   **Server → Backups**

3. Create a backup.
4. Download a copy and store it somewhere safe.

### 3. Back Up the Entire Server

For additional protection, stop the server first:

```bash
pes2021-server stop
```

Then copy:

```text
C:\PES2021-Server
```

to another drive or backup location.

This protects your server identity, player data, configuration, and other files.

### 4. Restore Your Server

1. Stop the server.
2. Restore your saved data directory.
3. Make sure the restored folder is still located at:

   ```text
   C:\PES2021-Server
   ```

4. Start the server again.

**Never replace or delete your `identity.key` unless you intentionally want to establish a different server identity.**

---

## Troubleshooting

### 1. The Server Doesn't Start

Try the following:

- Make sure Ubuntu is installed correctly.
- Verify that WSL2 is running.
- Check whether the server executable exists:

  ```bash
  ls -l ~/.local/share/pes2021-server/
  ```

- Check whether the server service is running:

  ```bash
  pes2021-server
  ```

- Restart WSL2:

  ```powershell
  wsl --shutdown
  ```

- Open Ubuntu again and try starting the server.

If the installation is damaged, the original installation command can be run again to repair or update it.

### 2. Friends Cannot Connect to the Server

Check the following:

- Everyone must be connected to the same Radmin VPN network.
- Verify that the host's Radmin IP address is correct.
- Make sure Windows Firewall allows the required TCP and UDP ports.
- Confirm that WSL2 mirrored networking is enabled.
- Restart WSL2 after changing network settings.
- Verify that the server is running.

### 3. Cannot Access the Server Webpage

Try accessing the local server page:

```text
http://localhost:8080
```

If it doesn't work:

- Verify that the server is running.
- Check whether port 8080 is already being used.
- Check the server console for errors.
- Confirm that the Windows firewall rules were created successfully.

### 4. Player Data or Database Isn't Saving

- Verify that the server data directory exists.
- Make sure the directory is writable.
- Keep the server data directory at its configured location.
- Avoid deleting or moving `identity.key` while the server is running.
- Back up the entire server directory regularly.

**Important:** Moving the launcher does not move the server database or change its identity. The configured `--data` directory determines where the application stores its data.

### 5. Radmin VPN Connection Problems

- Ensure everyone is connected to the same network.
- Verify that the host's Radmin IP address hasn't changed.
- Restart Radmin VPN if the connection is unstable.
- Make sure Windows Firewall isn't blocking Radmin VPN traffic.

### 6. Mod Download Doesn't Work

- Make sure the server webpage is accessible.
- Try downloading the mod through `localhost:8080` on the host PC.
- Check whether the browser or antivirus is blocking the download.
- Ensure `dinput8.dll` is placed next to `PES2021.exe`.
- Make sure the downloaded file came from the correct server.

### 7. Unable to Connect With Opponent

If players can log in but cannot establish a match:

- Make sure both players are searching for a match simultaneously.
- Verify that both players have downloaded the latest mod from the host.
- Check whether Windows Firewall is blocking direct connections.
- Check the server's TURN relay configuration.
- Review `pes2021-online.log` inside the game folder.

### 8. The Match Ends Immediately After Kick-Off

This can happen when players are using incompatible or outdated mod versions.

Try the following:

1. Both players download the latest mod again.
2. The host updates the server through the admin panel.
3. Restart PES 2021.
4. Try another match.

### 9. Admin Panel Says PES 2021 Isn't Installed

Some administration features, particularly the Game Data editor and Live Update functionality, require access to PES 2021's game files on the server computer.

When hosting inside WSL2, the server may not automatically discover a Windows Steam installation.

Check that:

- Your Windows PES 2021 installation is accessible from Ubuntu.
- The correct Steam library is configured.
- The game contains the required data files.

For example, a Windows G: drive is accessible through:

```text
/mnt/g/
```

This is an advanced configuration. The exact Steam library setup depends on your installation location.

Note that the Game Data editor is optional and is not required for ordinary online matches.

### 10. Server Says a Port Is Already in Use

Another application or server instance may already be using one of the required ports.

Check for running server processes:

```bash
pgrep -a pes2021-server
```

Stop an existing server instance before attempting to start another.

---

## Security and Privacy

A few important precautions when hosting your own server:

- Only share your customized `dinput8.dll` with people you trust.
- Do not share your `identity.key` or complete server data directory.
- Keep backups somewhere private.
- Do not expose the admin panel to untrusted networks.
- Use a private Radmin VPN network with trusted members.
- Protect your Windows account and Ubuntu environment.

The server stores player information, including player names, Steam IDs, match results, and IP addresses.

For more information, consult the original developer's documentation.

---

## Credits and Acknowledgements

### Original Creator and Developer

Special thanks to **Mohamed Ali Rashad (Azrak)** for developing the original PES 2021 Online Server project.

- **Creator:** [Mohamed Ali Rashad (Azrak)](https://github.com/AzrakHQ)
- **GitHub:** [@AzrakHQ](https://github.com/AzrakHQ)
- **Original Repository:** [pes2021-online-server](https://github.com/AzrakHQ/pes2021-online-server)
- **License:** MIT

### Additional Acknowledgements

The original developer also acknowledges:

- Nikow5's previous PES 2021 server research and development.
- The MGSV / MGO3 server-emulator community for prior research and contributions.

### About This Guide

This guide is an independent Windows 11 installation and configuration walkthrough.

The original server software, source code, installation scripts, and associated components belong to their respective authors.

All credit for the original server implementation goes to its original creator and contributors.

If you find this project useful, consider visiting the original repository, giving it a star, and supporting its developer.

---

## Disclaimer

This is an unofficial community guide.

This project is a fan preservation effort and is not affiliated with, endorsed by, or sponsored by Konami.

PES and eFootball are trademarks of Konami Digital Entertainment.

No original game files are included with the server project. Each player must own their own legitimate copy of PES 2021.

---

## Useful Links

- [Original PES 2021 Online Server Repository](https://github.com/AzrakHQ/pes2021-online-server)
- [Original Project Website](https://azrakhq.github.io/pes2021-online-server/)
- [Technical Documentation](https://azrakhq.github.io/pes2021-online-server/protocol.html)
- [How PES 2021 Online Works](https://azrakhq.github.io/pes2021-online-server/functions.html)
- [Radmin VPN](https://www.radmin-vpn.com/)
- [WSL2 Installation Guide](https://learn.microsoft.com/en-us/windows/wsl/install)

---

**Guide:** Windows 11 + Ubuntu (WSL2) + Radmin VPN

**Original Server Project:** AzrakHQ / PES 2021 Online Server

**Original Project License:** MIT
