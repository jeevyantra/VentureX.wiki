## Operating System
### Installing Ubuntu Server 22.04 on Raspberry Pi (Headless)
1. Install **Raspberry Pi Imager** from [raspberrypi.com/software](https://www.raspberrypi.com/software/).
2. Insert your SD Card into the computer and open Raspberry Pi Imager software.
3. Select Raspberry Pi Device (e.g., RASPBERRY PI 4), Operating System (Other-general-purpose OS -> Ubuntu -> **UBUNTU SERVER 22.04 LTS (64-BIT)**) and choose the SD card from the Storage.
4. Next, Edit Settings. Enable SSH (Use password authentication). Set username and password. Configure Wi-Fi. Then, write to your SD Card.
5. After writing to the SD Card is done, insert the SD Card into the Raspberry Pi and power the Pi using power adapter (don't use PC for powering) to boot it.

<div align="center">
  <img src="https://github.com/jeevyantra/VentureX/blob/main/assets/images/raspberry_imager_setup.png" alt="">
</div>

### Update and Timing Issues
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

### Other Useful Tools
1. VS Code
```bash
wget https://github.com/coder/code-server/releases/download/v4.96.2/code-server_4.96.2_amd64.deb
```

