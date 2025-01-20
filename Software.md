# Operating System
## Installing Ubuntu Server 22.04 on Raspberry Pi (Headless)
1. Install **Raspberry Pi Imager** from [raspberrypi.com/software](https://www.raspberrypi.com/software/).
2. Insert your SD Card into the computer and open Raspberry Pi Imager software.
3. Select Raspberry Pi Device (e.g., RASPBERRY PI 4), Operating System (Other-general-purpose OS -> Ubuntu -> **UBUNTU SERVER 22.04 LTS (64-BIT)**) and choose the SD card from the Storage.
4. Next, Edit Settings. Enable SSH (Use password authentication). Set username and password. Configure Wi-Fi. Then, write to your SD Card.
5. After writing to the SD Card is done, insert the SD Card into the Raspberry Pi and power the Pi using power adapter (don't use PC for powering) to boot it.

<div align="center">
  <img src="https://github.com/jeevyantra/VentureX/blob/main/assets/images/raspberry_imager_setup.png" alt="">
</div>

## Update and Timing Issues
- To update the package index and upgrade installed packages:
```bash
sudo apt update && sudo apt upgrade -y
```

- Verify system's current local time:
```bash
timedatectl status
```

If it's not correct, synchronize its system clock with ntp server:
```bash
sudo timedatectl set-ntp true
```

If it didn't work, you can update it manually:
```bash
sudo timedatectl set-time "YYYY-MM-DD HH:MM:SS"
```

Example:
```bash
sudo timedatectl set-time "2025-01-12 13:45:00"
```

## Other Useful Tools
### 1. VS Code
Try installing Code using:
```bash
sudo snap install --classic code
```

If it didn't work, try the following.

Download Code Server from https://github.com/coder/code-server. Under "Releases", select a server as per the architecture (e.g., arm64), copy its link and download it using:
```bash
wget https://github.com/coder/code-server/releases/download/vxxxx/code-server_xxxx_xxxxx.deb
```
Example:
```bash
wget https://github.com/coder/code-server/releases/download/v4.96.2/code-server_4.96.2_arm64.deb
```

**Install** it using:
```bash
dpkg -i code-server_xxxx_xxxx.deb
```

Example:
```bash
dpkg -i code-server_4.96.2_arm64.deb
```

To **run** the code, use:
```bash
code-server
```
but running the ip address of the server provided, we can't use it.

Now, run:
```bash
code-server --bind-addr 0.0.0.0:<port>
```

Example:
```bash
code-server --bind-addr 0.0.0.0:8080
```

Now, you can run on your server IP. Type `<your pi ip>:<port>` in your browser to run the server.

Check the config file *~/.config/code-server/config.yaml* for the checking/changing password required on the web by:
```bash
sudo nano ~/.config/code-server/config.yaml
```
and run the server again.

### 2. Git
To install git, use the command:
```bash
sudo apt install git
```