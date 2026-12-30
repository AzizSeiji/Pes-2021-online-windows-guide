# Complete Guide: Hosting PES 2021 Online Server on Windows 11 (WSL2 + Radmin VPN)

This guide walks you through hosting your own **PES 2021 Online Server** on **Windows 11** using **Ubuntu (WSL2)** and **Radmin VPN**, with all server files and player data stored inside a Windows folder.

---

## Part 1: Install Ubuntu (WSL2) & the Server

1. **Install Ubuntu on Windows**:
   * Open **PowerShell as Administrator** and run:
     ```powershell
     wsl --install -d Ubuntu
     ```
   * Restart your PC if prompted, open **Ubuntu** from the Start menu, and create a Linux username and password.

2. **Install the PES 2021 Server**:
   * Inside the **Ubuntu** terminal, paste and run:
     ```bash
     curl -fsSL https://raw.githubusercontent.com/AzrakHQ/pes2021-online-server/main/run.sh | sh
     ```
   * Once the installation finishes, stop the default background service so you can run the server with your Radmin VPN IP:
     ```bash
     ~/.local/share/pes2021-server/pes2021-server stop
     ```

---

## Part 2: Configure Windows Networking & Firewall for Radmin VPN

1. **Set up Radmin VPN**:
   * Open **Radmin VPN**, create a network (or join an existing one), and copy your **Radmin IP address** (for example, `26.x.x.x`).

2. **Enable WSL2 Mirrored Networking & Open Firewall Ports**:
   * Open **PowerShell as Administrator** on Windows and run the following commands to share your Radmin VPN adapter with WSL2 and allow incoming TCP/UDP game traffic:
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

1. **Create a dedicated server folder** on Windows (for example, `C:\PES2021-Server`) so your `identity.key` and player database always stay in one place.
2. Inside that folder, right-click → **New** → **Text Document**, and paste the following lines (**replace `26.x.x.x` with your own Radmin VPN IP**):
   ```bat
   @echo off
   title PES 2021 Server (Radmin VPN)
   cd /d "%~dp0"
   wsl -d Ubuntu -e bash -c "$HOME/.local/share/pes2021-server/pes2021-server stop; pkill -x pes2021-server; exec $HOME/.local/share/pes2021-server/pes2021-server serve --host 0.0.0.0 --public-ip 26.x.x.x"
   pause
   ```
   *(Note: `cd /d "%~dp0"` ensures the server always saves and loads its database inside the exact folder where the `.bat` file is located.)*
3. Click **File** → **Save As**, set **Save as type** to **All Files (*.*)**, and save it as **`Start PES 2021 Server.bat`**.
4. **Double-click `Start PES 2021 Server.bat`** to start the server—keep this terminal window open while playing.

---

## Part 4: Download the Mod & Play

1. **Open your server's Radmin page** in your browser (using your own Radmin IP):
   `http://26.x.x.x:8080`
2. Click **Download the mod** to save `dinput8.dll`.
3. **Place `dinput8.dll`** directly into your PES 2021 installation folder next to `PES2021.exe`.
4. **Share `http://26.x.x.x:8080`** with all friends in your Radmin VPN network so they can download `dinput8.dll` and place it next to their `PES2021.exe`.
5. **Manage your server**: Open `http://localhost:8080/admin` anytime to view online players, match history, leagues/cups, or backups.
6. **Play**: Launch **PES 2021** → **eFootball** → **Quick Match** (or **Friendly Match Lobby**) and enter your player name when prompted.
