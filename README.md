
# PES 2021 Online Server – Windows 11 (WSL2 + Radmin VPN)

This guide walks you through hosting your own **PES 2021 Online Server** on **Windows 11** using **Ubuntu (WSL2)** and **Radmin VPN**, with server files and player data stored inside a Windows folder.

## Table of Contents

- [Part 1: Install Ubuntu (WSL2) & the Server](#part-1-install-ubuntu-wsl2--the-server)
- [Part 2: Configure Windows Networking & Firewall](#part-2-configure-windows-networking--firewall-for-radmin-vpn)
- [Part 3: Create a One-Click Launcher](#part-3-create-a-one-click-bat-launcher)
- [Part 4: Download the Mod & Play](#part-4-download-the-mod--play)
- [Troubleshooting](#troubleshooting)
- [Credits & Acknowledgements](#credits--acknowledgements)

---

## Part 1: Install Ubuntu (WSL2) & the Server

### 1. Install Ubuntu on Windows

1. Open **PowerShell as Administrator**.
2. Run:

   ```powershell
   wsl --install -d Ubuntu
   ```

3. Restart your PC if prompted.
4. Open **Ubuntu** from the Start menu.
5. Create your Linux username and password.

### 2. Install the PES 2021 Server

Inside the Ubuntu terminal, paste and run:

```bash
curl -fsSL https://raw.githubusercontent.com/AzrakHQ/pes2021-online-server/main/run.sh | sh
```

Once installation finishes, stop the default background service so you can run the server with your Radmin VPN IP:

```bash
~/.local/share/pes2021-server/pes2021-server stop
```

---

## Part 2: Configure Windows Networking & Firewall for Radmin VPN

### 1. Set Up Radmin VPN

1. Open **Radmin VPN**.
2. Create a new network or join an existing one.
3. Copy your **Radmin VPN IP address** (for example, `26.x.x.x`).

### 2. Enable WSL2 Mirrored Networking & Open Firewall Ports

Open **PowerShell as Administrator** and run the following commands:

```powershell
# 1. Enable Mirrored Networking & Loopback Hairpinning for WSL2
Set-Content -Path "$env:USERPROFILE\.wslconfig" -Value "[wsl2]`nnetworkingMode=mirrored`n`n[experimental]`nhostAddressLoopback=true" -Encoding ASCII

# 2. Allow WSL2 inbound connections
Set-NetFirewallHyperVVMSetting -Name '{40E0AC32-46A5-438A-A0B2-2B479E8F2E90}' -DefaultInboundAction Allow

# 3. Open PES 2021 Server ports in Windows Defender Firewall
New-NetFirewallRule -DisplayName "PES 2021 Server TCP" -Direction Inbound -LocalPort 80,8080,10000,5349 -Protocol TCP -Action Allow

New-NetFirewallRule -DisplayName "PES 2021 Server UDP" -Direction Inbound -LocalPort 3478,5350,7600,49160-49179 -Protocol UDP -Action Allow

# 4. Restart WSL2 to apply network settings
wsl --shutdown
```

---

## Part 3: Create a One-Click `.bat` Launcher

### 1. Create a Dedicated Server Folder

Create a folder on Windows, for example:

```text
C:\PES2021-Server
```

This folder will be used to keep your `identity.key` and player database in one place.

### 2. Create the Launcher

Inside that folder:

1. Right-click → **New** → **Text Document**.
2. Open the text document.
3. Paste the following code.
4. Replace `26.x.x.x` with your own Radmin VPN IP address.

```bat
@echo off
title PES 2021 Server (Radmin VPN)
cd /d "%~dp0"
wsl -d Ubuntu -e bash -c "$HOME/.local/share/pes2021-server/pes2021-server stop; pkill -x pes2021-server; exec $HOME/.local/share/pes2021-server/pes2021-server serve --host 0.0.0.0 --public-ip 26.x.x.x"
pause
```

**Note:** `cd /d "%~dp0"` sets the Windows working directory to the folder containing the `.bat` file. This alone does not guarantee that WSL stores its database or identity files there; that depends on the server application's data-directory configuration.

### 3. Save the Launcher

1. Click **File → Save As**.
2. Set **Save as type** to `All Files (*.*)`.
3. Save the file as:

   ```text
   Start PES 2021 Server.bat
   ```

### 4. Start the Server

Double-click `Start PES 2021 Server.bat` to start your server.

**Keep the terminal window open while playing.**

---

## Part 4: Download the Mod & Play

### 1. Open Your Server's Radmin Page

Open your browser and enter your own Radmin VPN IP:

```text
http://26.x.x.x:8080
```

Replace `26.x.x.x` with your actual Radmin VPN IP address.

### 2. Download the Mod

Click **Download the mod** to download `dinput8.dll`.

### 3. Install the Mod

Place `dinput8.dll` directly inside your PES 2021 installation folder, next to:

```text
PES2021.exe
```

### 4. Share the Mod With Friends

Share your server's Radmin address with everyone in your Radmin VPN network:

```text
http://26.x.x.x:8080
```

Your friends can download `dinput8.dll` from your server and place it next to their own `PES2021.exe`.

### 5. Manage Your Server

Open the administration panel:

```text
http://localhost:8080/admin
```

From there, you can manage:

- Online players
- Match history
- Leagues and cups
- Server backups

### 6. Start Playing

1. Launch **PES 2021**.
2. Select **eFootball**.
3. Select **Quick Match** or **Friendly Match Lobby**.
4. Enter your player name when prompted.
5. Enjoy playing with your friends!

---

## Troubleshooting

### 1. The Server Doesn't Start

Try the following:

- Make sure Ubuntu is installed correctly.
- Verify that the server installation completed successfully.
- Restart WSL2:

  ```powershell
  wsl --shutdown
  ```

- Open Ubuntu again and check whether the server executable exists:

  ```bash
  ls -l ~/.local/share/pes2021-server/
  ```

- Check whether another server process is already running:

  ```bash
  pgrep -a pes2021-server
  ```

### 2. Friends Cannot Connect to the Server

Check the following:

- Everyone must be connected to the same Radmin VPN network.
- Verify that your Radmin VPN IP is correct.
- Make sure Windows Defender Firewall allows the required TCP and UDP ports.
- Confirm that WSL2 mirrored networking is enabled.
- Restart WSL2 after changing network settings.
- Check that the server is listening on the expected network interfaces.

### 3. Cannot Access the Server Webpage

Try accessing the local server page:

```text
http://localhost:8080
```

If it doesn't work:

- Verify that the server is running.
- Check whether port 8080 is already being used by another application.
- Check the server terminal for errors.
- Confirm that the firewall rules were created successfully.

### 4. Player Data or Database Isn't Saving

- Check that the server's data directory exists.
- Verify that the Windows folder is writable if using it for persistent storage.
- Avoid deleting or moving `identity.key` and database files while the server is running.
- Back up your server data regularly.

**Important:** The launcher's working-directory command does not automatically relocate the server's data directory. Configure the application's data path separately if you want all data stored in `C:\PES2021-Server`.

### 5. Radmin VPN Connection Problems

- Ensure Radmin VPN shows that you are connected to the same network as your friends.
- Verify that your Radmin IP address hasn't changed.
- Restart Radmin VPN if the connection is unstable.
- Make sure Windows Firewall isn't blocking Radmin VPN traffic.

### 6. Mod Download Doesn't Work

- Make sure your server webpage is accessible.
- Try downloading the mod using `localhost:8080` on the host PC.
- Check whether the browser is blocking the download.
- Ensure `dinput8.dll` is placed next to `PES2021.exe`, not inside another folder.

---

## Credits & Acknowledgements

Special thanks to the original creator and developer of the PES 2021 Online Server project.

**Original Creator:** [Mohamed Ali Rashad (Azrak)](https://github.com/AzrakHQ)

**GitHub Username:** [@AzrakHQ](https://github.com/AzrakHQ)

**Original Project Repository:**  
https://github.com/AzrakHQ/pes2021-online-server

The original project provides the server software, installation script, and associated components used in this guide.

This README is an independent installation and configuration guide explaining how to run the project on Windows 11 using WSL2 and Radmin VPN.

All original source code, software, and contributions remain the property of their respective authors and contributors.

Thank you to the original developer and everyone who has contributed to making online PES 2021 gameplay possible!

### Disclaimer

This is an unofficial community guide and is not affiliated with, endorsed by, or sponsored by Konami. PES and eFootball are trademarks of their respective owners.

---

**Original Project:** https://github.com/AzrakHQ/pes2021-online-server

**Guide:** Windows 11 + Ubuntu (WSL2) + Radmin VPN
