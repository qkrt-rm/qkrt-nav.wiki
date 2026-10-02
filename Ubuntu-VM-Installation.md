Please follow the instructions to install Ubuntu 22.04 on a virtual machine. Please let me know if you encounter errors. Also note, this worked on my machine and the interface may look different for you.

**Estimated time:** 1 hour (unless you've done this before)

## 1. Download the ISO

The ISO is the disk image file which contains the Ubuntu installer.

- Go to the official Ubuntu site: <https://releases.ubuntu.com/jammy/>
- Download the **Desktop ISO** (5.9 GB), double check it's version 22.04.0X

## 2. Install VirtualBox

- Get VirtualBox from Oracle's site: <https://www.virtualbox.org/wiki/Downloads>
- Install it (**MAC USERS: DOWNLOAD THE MAC VERSION**)
- Also install the **VirtualBox Extension Pack** (adds USB 2/3, better graphics, etc.). This is found on the same website (right hand side of the screen)

![VirtualBox downloads page: platform packages on the left, Extension Pack on the right](images/virtualbox-downloads.png)

## 3. Create a New VM

1. Open VirtualBox → **New**.
2. Name: "Ubuntu 22.04" (or whatever you like)
   - Type: Linux
   - Subtype: Ubuntu
   - Version: Ubuntu 22.04 Jammy Jellyfish (64-bit)
3. Select **ISO Image**, locate the ISO file in your directory, and select it
4. Ensure **"Skip Unattended Install"** is enabled

## 4. Adjust System Settings (important!)

Click on the **Hardware** settings tab:

- **Base Memory (RAM):** at least 4 GB (4096 MB), 8 GB (8192 MB) recommended
- **System → Processor:** give it 4 CPUs if your host can handle it, otherwise give it 2

> Note that you can modify these settings to whatever you want so long as you are above the minimum and your machine can handle it.

Select **Hard Disk**, create a Virtual Hard Disk:

- **Size:** 30 GB minimum, more is recommended. 50 GB should be more than enough.
- **Format:** VDI

Click **Finish**.

Once completed, right click on the new VM (virtual machine) and select **Settings**. You will see more settings here. Change the following:

- **Display:**
  - Video Memory: set to 128 MB, enable 3D acceleration. You will most likely get a black screen issue if this is not done.
- **Network:**
  - Default NAT works fine.

## 5. Boot and Install Ubuntu

> On Windows, if your mouse gets stuck inside the virtual machine, hit **Right Ctrl** (or Mac equivalent).

- Start the VM. Note that auto capture warnings may appear in the corner. Click the top left button in the warnings pane and it should go away, this is not important.
- The Ubuntu installer will launch.
- Choose **Try or Install Ubuntu**, hit Enter. You will see a black screen for about 30s–1min.
- Follow the installation prompts:
  - **Normal installation** and **download updates while installing Ubuntu** should already be pre-checked, nothing else needs to be selected.
  - Hit **Erase disk and install Ubuntu** (this is safe as you are inside the virtual machine, and this will not affect your host computer).
  - Set your timezone.
  - Create your account:
    - Enter your first name
    - Your computer's name should be something short like `firstname_vm` (e.g. `john_vm`)
    - It is best practice to also keep your username as your first name
    - Password is up to you, but I like to keep it short (e.g. `autonav`, or even `an`)
    - You may select auto login, but you will need your password later

When done, Ubuntu will install and reboot.

## 6. Install Guest Additions (for better performance)

This gives you shared clipboard, drag & drop, and auto-resizing windows.

1. With Ubuntu running → **Devices → Insert Guest Additions CD image**.
2. Inside Ubuntu, open a terminal (`Ctrl+Alt+T`) and run:
   ```bash
   sudo apt update
   sudo apt install build-essential dkms linux-headers-$(uname -r)
   cd /media/$USER/VBox_GAs_*/
   sudo ./VBoxLinuxAdditions.run
   ```
3. Reboot by typing in terminal:
   ```bash
   sudo reboot
   ```

Your window should now be resized!

## 7. Enable Extras (optional but nice)

- Enable bidirectional clipboard + drag-and-drop (**Settings → General → Advanced**).

After this, you'll have Ubuntu 22.04 running smoothly inside VirtualBox.

## Installing VS Code

Open a new terminal. Select all of these lines and paste them into the VM all at once (`Ctrl+Shift+V` to paste into a Linux terminal):

```bash
sudo apt update
sudo apt install software-properties-common apt-transport-https wget
wget -qO- https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > packages.microsoft.gpg
sudo install -o root -g root -m 644 packages.microsoft.gpg /usr/share/keyrings/
sudo sh -c 'echo "deb [arch=amd64 signed-by=/usr/share/keyrings/packages.microsoft.gpg] https://packages.microsoft.com/repos/code stable main" > /etc/apt/sources.list.d/vscode.list'
sudo apt update
sudo apt install code
```

After this is all done, launch it in the terminal by typing:

```bash
code
```

Once this is completed, you may choose to pin VS Code to your taskbar by right clicking on the icon and selecting **Add to Favourites**.

## Troubleshooting Potential Errors

### 🔧 1. Black Screen or Freeze on Boot

- Make sure the VirtualBox Extension Pack is installed.
- Increase video memory to 128 MB (**Settings → Display**).
- Enable 3D Acceleration.
- If it still hangs → disable 3D Acceleration and try again (some GPUs don't like it).
- Check that the VM type is set to Ubuntu (64-bit), not just "Linux".

### 🔧 2. "Kernel driver not installed (rc=-1908)" error

- On Windows/macOS hosts: make sure virtualization is enabled in BIOS/UEFI.
  - Intel: Enable VT-x
  - AMD: Enable AMD-V
- On Linux hosts, run:
  ```bash
  sudo apt install virtualbox-dkms
  sudo modprobe vboxdrv
  ```

### 🔧 3. Guest Additions won't install

- Update packages and headers first:
  ```bash
  sudo apt update
  sudo apt install build-essential dkms linux-headers-$(uname -r)
  ```
- Then rerun:
  ```bash
  sudo /media/$USER/VBox_GAs*/VBoxLinuxAdditions.run
  ```
- If auto-mount fails, manually mount the Guest Additions ISO:
  - **Devices → Insert Guest Additions CD**
  - Run:
    ```bash
    sudo mount /dev/cdrom /mnt
    cd /mnt
    sudo ./VBoxLinuxAdditions.run
    ```

### 🔧 4. Screen Doesn't Resize / Resolution is Stuck

- After the Guest Additions install, reboot.
- In Ubuntu, run:
  ```bash
  sudo VBoxClient --vmsvga
  ```
- In VM settings, under **Display → Graphics Controller**, choose **VMSVGA** (not VBoxVGA).

### 🔧 5. "VT-x/AMD-V not available" error

- Enable virtualization in BIOS/UEFI (often under "Advanced" → "CPU settings").
- On Windows 11: disable Hyper-V, because it conflicts with VirtualBox. Search for `cmd` in your search bar, run it as an administrator, and type:
  ```
  dism.exe /Online /Disable-Feature:Microsoft-Hyper-V-All
  ```
  Then reboot.

### 🔧 6. No Internet in VM

- Default NAT usually works. If not:
  - Go to **Settings → Network → Adapter 1** → set to **Bridged Adapter**.
  - Restart the VM.

### 🔧 7. Laggy Performance

- Give at least:
  - 2 CPU cores (**Settings → System → Processor**)
  - 4 GB RAM if the host has enough
- Use SSD storage for the VM disk if possible.
- Enable I/O APIC in **System → Motherboard**.
