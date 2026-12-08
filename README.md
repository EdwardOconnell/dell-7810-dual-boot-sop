<p align="center">
  <img src="assets/eds-logo-header.png" alt="Edward O'Connell, Cyber Security Professional" width="520">
</p>

# SOP: Dell Precision 7810 Rebuild — Windows 11 26H2 + Ubuntu 26.04 Dual Boot

**Author:** Edward Charles O'Connell III · **Last updated:** Dec 7, 2026

## Contents

- [Overview](#overview)
- [Phase 1: Back up the old Windows 10 install](#phase-1-back-up-the-old-windows-10-install)
- [Phase 2: Ventoy USB and Windows 11 26H2 install](#phase-2-ventoy-usb-and-windows-11-26h2-install)
- [Phase 3: Network fixes](#phase-3-network-fixes)
- [Phase 4: Install Ubuntu 26.04 and get it online](#phase-4-install-ubuntu-2604-and-get-it-online)
- [Phase 5: Wi-Fi 7 USB driver (RTL8912AU) on Ubuntu](#phase-5-wi-fi-7-usb-driver-rtl8912au-on-ubuntu)
- [Phase 6: Updates, kernels, NVIDIA driver and firmware](#phase-6-updates-kernels-nvidia-driver-and-firmware)
- [Phase 7: Repartition for a 500 GB games drive](#phase-7-repartition-for-a-500-gb-games-drive)
- [Phase 8: Steam and gaming setup](#phase-8-steam-and-gaming-setup)
- [Phase 9: Claude Desktop and Cowork](#phase-9-claude-desktop-and-cowork)
- [Verification, maintenance and troubleshooting](#verification-maintenance-and-troubleshooting)

## Overview

This SOP records how the Dell Precision Tower 7810 was taken from Windows 10 to a working **Windows 11 26H2 + Ubuntu 26.04 LTS dual boot** on Dec 5–7, 2026. It ends with full gigabit internet over Wi-Fi 7 (1.1 Gbps on fast.com), the NVIDIA driver, a 500 GB games partition, Steam and Claude Desktop. Follow the phases in order to rebuild the same machine or a similar one.

### Hardware

| Component | Detail |
| --- | --- |
| Model | Dell Precision Tower 7810 (one of two CPU sockets filled) |
| CPU | Intel Xeon E5-2620 v3 (6 cores / 12 threads, not on the Windows 11 supported list) |
| RAM | 32 GB |
| GPU | PNY GeForce GTX 960, 4 GB (Maxwell) |
| Drive | Samsung 870 QVO 1 TB SATA SSD (`/dev/sda`) |
| Wi-Fi | Realtek RTL8912AU USB Wi-Fi 7 adapter (USB ID `0bda:8912`), in a USB 3 port |
| Wired NIC | Onboard Intel, `enp0s25` in Ubuntu |
| Other | Logitech Unifying Receiver |

### Final disk layout (931.5 GB)

| Partition | Size | Type | Use |
| --- | --- | --- | --- |
| sda1 | 200 MB | FAT32 (EFI) | Boot loaders for both systems |
| sda2 | 16 MB | MSR | Windows reserved |
| sda3 | 370 GB | NTFS | Windows 11 C: |
| sda6 | 500 GB | ext4, label `Games` | Steam library at `/mnt/games` |
| sda5 | 60 GB | ext4 | Ubuntu 26.04 root `/` |
| sda4 | 892 MB | NTFS | Windows Recovery |

The table follows the physical order on the disk. Partition numbers are not in disk order.

### Final software state

- **Windows 11 26H2**, installed with the hardware check bypassed. It runs on the 24H2 base, so `ver` reports build 26100.
- **Ubuntu 26.04.1 LTS**, kernel `7.0.0-48-generic` (HWE track), with `7.0.0-44` kept as a backup.
- **Wi-Fi:** morrownr `rtw89` driver through DKMS, connected to `88U5G` at 160 MHz.
- **Graphics:** `nvidia-driver-580` version 580.196.07, plus the 32-bit libraries.
- **Secure Boot:** off. Hardware virtualization (VT-x): on.

### What you need

- A Ventoy USB stick (Phase 2) with the Windows 11 and Ubuntu 26.04 ISOs.
- A temporary wired connection for setup. The M4 MacBook Air worked for this, using macOS Internet Sharing through a USB-C Ethernet adapter and a 3 ft Cat 8 cable.
- A Microsoft account for Windows setup, a Steam account and a Claude account.
- The Ryzen PC, for preparing the USB stick.

> **Note:** commands below use `wlx<adapter>` for the Wi-Fi interface. Run `iw dev` to find your own adapter's name; on Ubuntu it starts with `wlx` followed by the adapter's MAC address.

## Phase 1: Back up the old Windows 10 install

Everything worth keeping was gathered into one folder and uploaded to Google Drive before anything was wiped. The upload showed 147 of 147 items complete.

1. Create a dated folder on the Desktop, for example `PC Backup 2026-12-05`.
2. Copy in what can't be downloaded again:
    - **Projects:** the JavaMemoryEditor source. Skip the duplicate zip.
    - **Resumes:** the current PDF versions.
    - **Outlook:** the `.pst` data file (`Outlook1.pst`).
    - **Ventoy:** `ventoy.json`, a backup copy of it, and the `themes\gadgetmates` folder (81 icons).
    - **Extras:** personal images, audio and video clips.
3. Upload the folder to Google Drive and check that the item count matches.
4. Confirm the upload finished before going to Phase 2. The next phase erases the drive.

## Phase 2: Ventoy USB and Windows 11 26H2 install

Windows 11 26H2 was installed from a Ventoy USB with the hardware check bypassed. The "Let's connect you to a network" screen could only be passed by giving the Dell a real wired connection through the Mac.

### 2a. Build the Ventoy USB (on the Ryzen)

1. In `diskpart`, confirm the right disk with `list disk`, then `select disk 3` and `detail disk`. It must show **PNY USB 3.0 FD** and must not be a boot disk. Then run `clean`.
2. Install Ventoy to the stick with Ventoy2Disk.
3. Copy the theme to `F:\ventoy\themes\xp\`. It's the gadgetmates theme with `background.png` replaced by the XP Bliss wallpaper, upscaled to 1024×768 as a 24-bit PNG.
4. Create `F:\ventoy\ventoy.json`:

```json
{
    "control": [
        { "VTOY_DEFAULT_MENU_MODE": "1" },
        { "VTOY_FILT_DOT_UNDERSCORE_FILE": "1" }
    ],
    "theme": {
        "file": "/ventoy/themes/xp/theme.txt",
        "gfxmode": "1024x768"
    }
}
```

5. Copy the ISOs into `F:\Windows`, `F:\Linux` and `F:\Tools`. Verify the SHA-256 hash of anything downloaded with `Get-FileHash`.

### 2b. Install Windows 11

1. Boot the Dell from the USB in **UEFI** mode and pick the Windows 11 26H2 ISO.
2. Bypass the hardware check, which is needed because the Xeon E5 v3 isn't on Microsoft's CPU list. Press **Shift+F10** and add the `LabConfig` registry values (`BypassTPMCheck`, `BypassSecureBootCheck`, `BypassCPUCheck`).
3. To confirm the build, press Shift+F10 and run `ver`. It shows **10.0.26100.9457**. That's expected, because 26H2 is an enablement package on the 24H2 (build 26100) base.
4. Finish the install. The 7810 shows the **Windows logo, not the Dell logo**, while booting the installer. That's normal: its older firmware doesn't provide a boot logo (BGRT) to Windows.

### 2c. Get past the network screen (OOBE)

The usual bypasses don't work on this build: the `BypassNRO` registry value and ending `oobenetworkconnectionflow` both just return to the same screen. iPhone USB tethering also fails, because Windows setup has no Apple driver.

1. On the Mac, connect the USB-C Ethernet adapter and run a Cat 8 cable to the Dell.
2. Open **System Settings → General → Sharing → Internet Sharing**. Share from Wi-Fi **to** the USB Ethernet adapter, then turn it on.
3. The Dell gets a 192.168.2.x address and setup continues.
4. Sign in with the Microsoft account when asked.

## Phase 3: Network fixes

Internet speed went from about 94 Mbps to 878 Mbps after replacing a damaged cable. The USB Wi-Fi 7 adapter needed one Windows service turned on.

### 3a. Slow internet: a cable limited to 100 Mbps

- **Symptom:** about 92–94 Mbps both down **and** up on a gigabit plan. The BE88U's built-in speed test showed 93.66 / 94.17 Mbps.
- **Why it matters:** an almost identical speed in both directions, just under 100, means the Ethernet link dropped to 100 Mbps. That points to a bad cable, not the internet service.
- **Cause:** a creased flat "CAT7" cable between the Cox/Spectrum gateway and the RT-BE88U's WAN port.
- **Fix:** swap in a round cable. The router test then showed **877.85 / 114.52 Mbps**. Cable Matters Cat 8 cables (10 ft, 2-pack) were installed on Dec 7, 2026 as the permanent replacement.

### 3b. Wi-Fi 7 USB adapter shows no networks (Windows)

- **Symptom:** the RTL8912AU driver installs, but Windows reports Wi-Fi as unavailable and sees 0 networks.
- **Cause:** the **WLAN AutoConfig** service (`WlanSvc`) was stopped.
- **Fix,** in an admin PowerShell:

```powershell
Set-Service WlanSvc -StartupType Automatic
Start-Service WlanSvc
netsh wlan show interfaces
```

- **Result:** 29 networks appeared, and the adapter connected to `88U5.1G` using MLO (5 GHz channel 48 at 80 MHz plus 2.4 GHz) at **1441 Mbps**.
- The "0 MHz" band lines in `netsh` output are normal. They don't mean the radio is dead.

## Phase 4: Install Ubuntu 26.04 and get it online

Ubuntu 26.04 LTS was installed alongside Windows in a 60 GB ext4 partition. Two settings had to be fixed before it worked properly: the wired connection was set to Link-Local Only, and the clock was 8 hours off.

### 4a. Wired connection stuck on 169.254.x.x

- **Symptom:** `ping google.com` returns "Temporary failure in name resolution." `ip -br addr` shows `enp0s25 UP 169.254.218.237/16`, a self-assigned address.
- **Cause:** the wired profile's IPv4 method was set to **Link-Local Only**, so Ubuntu never asked the Mac for an address.
- **Fix:** go to **Settings → Network → Wired → gear → IPv4**, choose **Automatic (DHCP)**, click **Apply**, then toggle Wired off and on.
- **Check:**

```bash
ip -br addr        # enp0s25 should show 192.168.2.x
ping -c 3 google.com
```

### 4b. Clock 8 hours off (dual boot)

The hardware clock (RTC) holds **UTC**. Ubuntu reads it as UTC, and Windows was changed to do the same. Don't use `set-local-rtc 1`: it made the clock 8 hours fast instead of 8 hours slow.

```bash
sudo timedatectl set-local-rtc 0
sudo timedatectl set-timezone America/Los_Angeles
sudo timedatectl set-ntp true
sudo systemctl restart chrony     # 26.04 uses chrony, not systemd-timesyncd
sudo chronyc makestep             # jump to the correct time now
timedatectl                       # expect: System clock synchronized: yes
```

On **Windows**, in an admin PowerShell (also listed in Phase 7):

```powershell
reg add "HKLM\SYSTEM\CurrentControlSet\Control\TimeZoneInformation" /v RealTimeIsUniversal /t REG_DWORD /d 1 /f
```

### 4c. 12-hour clock

```bash
gsettings set org.gnome.desktop.interface clock-format '12h'
```

**Tip:** paste into the terminal with **Ctrl+Shift+V**. Pasting multi-line blocks can add junk like `^[[200~` to the first command, and a running `apt` can swallow the lines that follow. Run long installs one command at a time.

## Phase 5: Wi-Fi 7 USB driver (RTL8912AU) on Ubuntu

The adapter runs at Wi-Fi 7 160 MHz and about 2.5 Gbps link speed using the community **morrownr/rtw89** driver, installed through DKMS. Windows drivers can't be ported to Linux. Ubuntu's 7.0 kernel has no driver for this USB chip ([kernel list post](https://lkml.iu.edu/2605.1/00118.html)), and the morrownr driver supports the RTL8912AU on kernel 6.6 and newer ([repo](https://github.com/morrownr/rtw89)).

### 5a. Check the hardware (keep the wired connection for now)

```bash
uname -r                      # 7.0.0-xx-generic
lsusb | grep -i realtek       # ID 0bda:8912 ... 802.11be WLAN Adapter
```

### 5b. Install the driver

```bash
sudo apt update
sudo apt install -y git build-essential dkms linux-headers-$(uname -r) mokutil
git clone https://github.com/morrownr/rtw89
cd rtw89
sudo make cleanup_target_system      # removes any other rtw89 copies
sudo dkms install $PWD               # build + install for this kernel
sudo make install_fw                 # firmware (rtw8922a_fw-4)
sudo cp -v rtw89.conf /etc/modprobe.d/   # blacklists conflicting in-kernel drivers
mokutil --sb-state                   # "SecureBoot disabled" = no MOK step needed
sudo reboot
```

If Secure Boot is **enabled**, run `sudo mokutil --import /var/lib/shim-signed/mok/MOK.der` before rebooting, then choose **Enroll MOK** on the blue screen.

### 5c. Connect and verify

```bash
nmcli device wifi list                      # networks appear
nmcli device wifi connect 88U5G --ask
iw dev wlx<adapter> link                    # rx 2593.5 MBit/s 160MHz EHT-MCS 12
lsusb -t | grep -i rtw89                    # must say 5000M (USB 3), not 480M
```

### 5d. Use 88U5G, not the MLO network

| Network | Links | Speedtest down / up | Packet loss |
| --- | --- | --- | --- |
| 88U5G | 5 GHz only, 160 MHz | 821 / 115 Mbps | none |
| 88U5.1G (MLO) | 5 GHz + 2.4 GHz | 85 / 12.7 Mbps | 10.4% |

MLO connects on Linux (two "Link" sections in `iw`) but performs badly with this driver, so remove its saved profile:

```bash
nmcli connection delete 88U5.1G
nmcli connection modify 88U5G connection.autoconnect-priority 10
```

**Final result:** fast.com showed **1.1 Gbps down, 110 Mbps up**, with 13 ms latency idle and 47 ms under load, over Wi-Fi on 88U5G.

**6 GHz:** `ZenET8-6G` (channel 69) shows up in scans. The regulatory domain was already `US`. Connecting failed once with "No network found," because 6 GHz is scanned passively. Run `nmcli device wifi rescan` right before connecting.

## Phase 6: Updates, kernels, NVIDIA driver and firmware

The system was fully updated: 491 packages, 7 snaps and two kernel updates. The GTX 960 moved from the open-source nouveau driver to NVIDIA's 580 driver.

### 6a. Full system update

```bash
sudo apt update
sudo apt full-upgrade -y
dkms status        # BEFORE rebooting: rtw89 must show "installed" for the NEW kernel too
sudo reboot
```

If the new kernel's `rtw89` line is missing, run `sudo dkms autoinstall -k <new-kernel>-generic` before rebooting.

**Kernel history on this machine:** 7.0.0-14 (from the installer) → 7.0.0-44 → 7.0.0-48. Canonical built 7.0.0-48 on Dec 2, 2026, and it reached the Dell on Dec 6. Versions 45 and 46 were test builds that got replaced before release. Kernel 48 mainly fixes KVM (virtual machine) security bugs. Both the Wi-Fi driver (through DKMS) and the NVIDIA modules (prebuilt) updated automatically each time.

### 6b. Snaps and Firefox

```bash
snap refresh --list
pkill -f firefox            # snaps won't update while the app is running
sudo snap refresh
```

Firefox went from 149.0.2 to 162.0. Firefox is a snap on Ubuntu, so the apt `firefox` package doesn't change its version.

### 6c. NVIDIA driver for the GTX 960

Maxwell cards like the GTX 960 top out at NVIDIA's **580** driver branch. Use `nvidia-driver-580`, not the `-open` version, which only supports RTX 20-series and newer cards.

```bash
lspci -k | grep -A 3 -i vga      # before: Kernel driver in use: nouveau
ubuntu-drivers devices           # recommended: nvidia-driver-580
sudo ubuntu-drivers install nvidia:580
sudo reboot
nvidia-smi                       # GTX 960, Driver 580.196.07
```

- 580.196.07 was released by NVIDIA on Oct 21, 2026 and packaged by Ubuntu on Nov 17. It includes a fix for a black screen on kernel 7.0. The newer 580.196.11 will arrive through normal updates.
- Ubuntu installs **prebuilt, signed** NVIDIA modules for each kernel (`linux-modules-nvidia-580-*`). They are not rebuilt with DKMS.
- `nvidia-smi` says "CUDA Version: 13.0," but CUDA 13 programs don't support Maxwell. GPU compute work on this card needs CUDA 12.x builds.

### 6d. Clean up old kernels

```bash
sudo apt autoremove --purge -y
sudo apt purge -y linux-headers-7.0.0-14-generic linux-headers-7.0.0-14   # were marked manually installed
ls /usr/lib/modules              # expect only the current + one previous kernel
```

### 6e. Firmware Updater (Secure Boot certificates)

| Item | Change | Status |
| --- | --- | --- |
| UEFI CA | Microsoft 2011 → 2023 certificate added to the trusted list (db) | Applied |
| UEFI dbx | Block list 2023-05-01 → 2026-04-02 | Ready to apply, then reboot |
| KEK CA, Windows Production PCA | No update. Dell doesn't sign one for this model. | n/a |

These only take effect when **Secure Boot is on**, and it's off on this machine. They keep the Dell ready if Secure Boot is turned on later. The Firmware Updater checks the EFI partition before applying dbx, so neither system gets locked out.

## Phase 7: Repartition for a 500 GB games drive

Windows was shrunk from 870 GB to 370 GB, and the freed space became a separate ext4 `Games` partition. Ubuntu itself wasn't reinstalled or resized: Ubuntu's 60 GB partition sits after the Recovery partition, so growing it would have meant moving partitions.

### 7a. Prepare Windows (admin PowerShell)

```powershell
powercfg /h off      # turns off hibernation + Fast Startup (recommended for dual boot)
reg add "HKLM\SYSTEM\CurrentControlSet\Control\TimeZoneInformation" /v RealTimeIsUniversal /t REG_DWORD /d 1 /f
```

Then do a full **Restart**.

### 7b. Fix "volume may be corrupted" before shrinking

The first Shrink attempt failed with *"The volume you have selected to shrink may be corrupted. Use Chkdsk…"*.

```powershell
fsutil dirty query C:    # was: "Volume - C: is Dirty"
chkdsk C: /scan          # found problems to fix offline; 0 KB in bad sectors
chkdsk C: /f             # answer Y, then Restart and let it run at boot
fsutil dirty query C:    # after: "Volume - C: is NOT Dirty"
```

### 7c. Shrink C:

1. Press **Win+X → Disk Management**, right-click **C: → Shrink Volume**.
2. Enter **512000** MB (500 GB) and click Shrink.
3. Leave the space **Unallocated**. Don't format it in Windows.

Result: C: is 370.27 GB with 314.77 GB free.

### 7d. Create and mount the Games partition (Ubuntu)

```bash
sudo apt install -y gparted
sudo gparted        # New → ext4, Label: Games, full size → Apply
sudo mkdir -p /mnt/games
echo "LABEL=Games /mnt/games ext4 defaults,nofail 0 2" | sudo tee -a /etc/fstab
sudo systemctl daemon-reload
sudo mount -a
sudo chown $USER:$USER /mnt/games
sudo tune2fs -m 0 /dev/sda6     # ext4 reserves 5% for root; not needed on a data drive
df -h /mnt/games                # 492G available
grep Games /etc/fstab           # must be exactly ONE line
```

- `nofail` lets Ubuntu boot normally even if this partition has a problem.
- Don't put a Steam library on an NTFS (Windows) partition, because Proton games break there.
- `cat /sys/block/sda/queue/rotational` returns **0**, which confirms the drive is an SSD.

## Phase 8: Steam and gaming setup

Steam runs from Ubuntu's own package with 32-bit NVIDIA libraries and installs games to `/mnt/games`. Counter-Strike 2 is installed and runs natively.

### 8a. Install Steam

```bash
sudo dpkg --add-architecture i386
sudo apt update
sudo apt install -y steam-installer libnvidia-gl-580:i386
sudo apt install -y libnvidia-compute-580:i386 libnvidia-decode-580:i386 libnvidia-encode-580:i386 libnvidia-fbc1-580:i386
dpkg -l | grep 'nvidia.*i386'     # all at 580.196.07
```

- The *"nvidia-driver-libs:i386 required"* dialog is a **false alarm** on Ubuntu, because it looks for Debian's package name. Press OK.
- Steam installs itself to `~/.steam/debian-installation`.

### 8b. Configure Steam

1. **Settings → Storage → Add Drive →** `/mnt/games` → **⋯ → Make Default**.
2. **Settings → Compatibility →** turn on **Enable Steam Play for all other titles** (Proton).
3. Keep **Settings → Downloads → Shader Pre-Caching** on.
4. Let shader builds use all 12 CPU threads. This takes effect after Steam restarts:

```bash
echo "unShaderBackgroundProcessingThreads 12" >> ~/.steam/steam/steam_dev.cfg
steam -shutdown                     # clean exit from the terminal
```

### 8c. Per-game settings

- **Launch options** for CPU-heavy games such as CS2: `gamemoderun %command%`. GameMode was already installed with Steam.
- **CS2 on this hardware:** 1080p, Low, Boost Player Contrast on, MSAA none or 2×. The first launch compiles Vulkan shaders, which takes a few minutes.
- **GTA V:** buying *Enhanced* on Steam also gives you *Legacy*. Install **Legacy** on the Dell, since Enhanced's minimum is a GTX 1630 and an SSD. Story mode works through Proton. **GTA Online doesn't work on Linux** because of BattlEye, so use Windows for it.
- **Anti-cheat games that won't run on Linux:** Valorant, Fortnite, Apex Legends, Call of Duty, Rainbow Six Siege. Check [ProtonDB](https://www.protondb.com) before buying a game.

### 8d. Speed test from the terminal (Ookla CLI)

```bash
wget https://install.speedtest.net/app/cli/ookla-speedtest-1.2.0-linux-x86_64.tgz
tar xzf ookla-speedtest-1.2.0-linux-x86_64.tgz speedtest
sudo install speedtest /usr/local/bin/
speedtest          # type YES on first run
```

## Phase 9: Claude Desktop and Cowork

Claude Desktop 18.35363.2 (Linux beta) is installed from Anthropic's apt repository, and Cowork works because KVM, QEMU and vhost_vsock are all set up. Source: [Claude Desktop on Linux docs](https://code.claude.com/docs/en/desktop-linux).

### 9a. Add the repository and install

```bash
sudo apt install -y curl gnupg
sudo curl -fsSLo /usr/share/keyrings/claude-desktop-archive-keyring.asc https://downloads.claude.ai/claude-desktop/key.asc
gpg --show-keys /usr/share/keyrings/claude-desktop-archive-keyring.asc
# fingerprint must be: 31DDDE24DDFAB679F42D7BD2BAA929FF1A7ECACE
echo "deb [arch=amd64,arm64 signed-by=/usr/share/keyrings/claude-desktop-archive-keyring.asc] https://downloads.claude.ai/claude-desktop/apt/stable stable main" | sudo tee /etc/apt/sources.list.d/claude-desktop.list
sudo apt update && sudo apt install -y claude-desktop
```

The install also pulls in QEMU, OVMF and virtiofsd for Cowork, 46 packages in total. Updates arrive with `sudo apt upgrade`.

### 9b. Enable Cowork

```bash
kvm-ok                           # "KVM acceleration can be used" (VT-x already on in BIOS)
sudo usermod -aG kvm $USER       # then log out and back in
groups | grep -o kvm             # prints: kvm
ls -l /dev/vhost-vsock           # crw-rw---- root kvm
sudo modprobe vhost_vsock
echo vhost_vsock | sudo tee /etc/modules-load.d/vhost_vsock.conf   # load at every boot
lsmod | grep vhost_vsock
```

Not in the Linux beta yet: Computer Use and dictation.

## Verification, maintenance and troubleshooting

Run the checklist after any kernel update or reboot. Every item passed on Dec 6, 2026.

### Health check

```bash
uname -r                                   # 7.0.0-48-generic (or newer)
iw dev wlx<adapter> link | grep SSID       # SSID: 88U5G
lsusb -t | grep -i rtw89                   # 5000M
nvidia-smi | head -4                       # 580.196.07
dkms status                                # rtw89 installed for each kernel
df -h / /mnt/games                         # space on root and Games
timedatectl | grep synchronized            # yes
```

### Routine maintenance

1. `sudo apt update && sudo apt upgrade`. If a new kernel was installed, check `dkms status` before rebooting.
2. `sudo snap refresh` (close Firefox first).
3. `sudo apt autoremove --purge` after the new kernel has been running fine.
4. To boot the previous kernel, hold **Shift** or tap **Esc** at boot and choose **Advanced options for Ubuntu**.

### Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| ~94 Mbps both directions | Ethernet link stuck at 100 Mbps from a bad cable | Replace the cable (Phase 3a) |
| Windows sees 0 Wi-Fi networks | `WlanSvc` stopped | Set it to Automatic and start it (Phase 3b) |
| Ubuntu gets 169.254.x.x | IPv4 set to Link-Local Only | Change to Automatic (DHCP) (Phase 4a) |
| Clock 8 hours off | Windows and Ubuntu disagree on the RTC | RTC in UTC on both (Phase 4b) |
| Wi-Fi gone after a kernel update | DKMS didn't rebuild rtw89 | `sudo dkms autoinstall -k <kernel>` or boot the previous kernel |
| Slow speeds, high packet loss | Connected to MLO network 88U5.1G | Use 88U5G (Phase 5d) |
| Shrink fails: "may be corrupted" | NTFS dirty bit | `chkdsk C: /f` at reboot (Phase 7b) |
| Shutdown fails: "active block inhibitor" | An app is holding shutdown | `systemd-inhibit --list`, close it; `sudo systemctl poweroff -i` only if no firmware update is running |
| Cowork reports KVM or vsock errors | Not in kvm group or module not loaded | Phase 9b |

### Lessons learned

- A speed that is the same up and down and just under 100 Mbps almost always means a bad cable or port.
- Windows 11 26H2 reports build 26100 because it is an enablement package on the 24H2 base.
- For third-party Linux drivers, use DKMS so they rebuild automatically on every kernel update.
- On a dual boot, keep the hardware clock in UTC and set Windows to match.
- On Linux, check that a USB Wi-Fi adapter runs at USB 3 (`5000M`). USB 2 caps it around 250–300 Mbps.

### Open items

- [ ] Apply the UEFI dbx update in Firmware Updater, then reboot
- [ ] Rerun the router speed test on the new Cat 8 cable (installed Dec 7, 2026) and confirm the BE88U WAN port links at 1 Gbps or faster
- [ ] Choose a Bluetooth adapter: ASUS USB-BT500 (works now) or USB-BT600 (Bluetooth 6.0; full support expected with the 7.3 HWE kernel, about Feb 2027)
- [ ] Plexura server hardening: SSH key-only login, ufw firewall, DHCP reservation on the BE88U, automatic security updates
- [ ] Windows 27H2 (expected about Oct 2027) will be a full OS swap and will need the hardware-check bypass again

---

<p align="center">
  <img src="assets/eo-logo.jpg" alt="EO logo" width="120"><br>
  © 2027 Edward Charles O'Connell III. All rights reserved.
</p>
