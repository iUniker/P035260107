# iUniker 3.51-inch LCD Quick Start

**Model:** MZP351HV00TR / P035260107  
**For:** Raspberry Pi Zero, Zero W/WH, and Zero 2 W/2 WH

This setup keeps your existing Raspberry Pi operating system, applications,
network settings, and user files. Choose **one** installation method below.

> **Before connecting the LCD:** shut down the Raspberry Pi, disconnect power,
> align all 40 pins carefully, remove other GPIO HATs for the first test, and
> disconnect HDMI.

## Method 1 - Online install (recommended)

Open Terminal on the Raspberry Pi, or connect by SSH. Copy the complete command
below, paste it as **one line**, and press Enter once:

```bash
curl -fL --retry 3 --retry-all-errors https://raw.githubusercontent.com/iUniker/P035260107-easy-setup/main/install.sh -o ~/iuniker-mzp351-install.sh && sudo bash ~/iuniker-mzp351-install.sh --reboot
```

The installer checks compatibility, backs up `config.txt`, adds the display
configuration, and restarts the Raspberry Pi automatically.

## Method 2 - Offline ZIP

Use this when the Raspberry Pi cannot access GitHub.

1. [Download the offline installation ZIP](https://github.com/iUniker/P035260107-easy-setup/releases/download/v0.4.3-engineering.1/iUniker-MZP351-Offline-Setup.zip).
2. Transfer the ZIP to the Raspberry Pi and extract the complete folder.
3. On Raspberry Pi OS Desktop, double-click **INSTALL** and choose **Execute**
   or **Run** if prompted.

On Raspberry Pi OS Lite or a headless system, open Terminal in the extracted
folder and run:

```bash
bash INSTALL
```

## Illustrated guide

[Open the English Quick Start PDF](iUniker-MZP351-Quick-Start.pdf) for system
selection, expected results, troubleshooting, safe connection, and GPIO usage.

## Important compatibility notes

- The current supported target is the Raspberry Pi Zero family using current
  Raspberry Pi OS firmware, kernel, and overlays.
- Ubuntu, RetroPie, Batocera, Kali, LibreELEC, Android, and custom kernels are
  not supported unless the exact release has been tested.
- This is a resistive touchscreen. It needs light pressure and does not support
  multi-touch gestures.
- The LCD uses the full 40-pin connector and may conflict with other GPIO HATs,
  DPI displays, SPI0 devices, GPIO18, or GPIO27 devices.

The previous manual TXT installation files have been retired. Use one of the
two methods above.
