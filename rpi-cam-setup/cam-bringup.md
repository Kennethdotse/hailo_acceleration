# Camera + Hailo Streaming and Detection

Notes on setting up a Raspberry Pi camera and a Hailo AI accelerator on a Raspberry Pi 5, viewing the detection stream remotely, and the problems hit along the way (especially power).

## Goal

Run object detection on the Pi camera feed using the Hailo accelerator, and watch the result remotely from a PC, since the Pi is accessed over SSH with no monitor.


## Setup steps
![RPI Camera on the Pi 5](../images/Picture1.jpg)

### 1. Camera

Power off, connect the camera to a CSI port using the 22-pin cable, then connect:
``` bash
ssh ken@raspberrypi.local
``` 
and enter your password and test the camera:
```bash
rpicam-hello --list-cameras
```
```cpp
Available cameras
-----------------
0 : ov5647 [2592x1944 10-bit GBRG] (/base/axi/pcie@1000120000/rp1/i2c@88000/ov5647@36)
    Modes: 'SGBRG10_CSI2P' : 640x480 [62.50 fps - (16, 0)/2560x1920 crop]
                             1296x972 [46.34 fps - (0, 0)/2592x1944 crop]
                             1920x1080 [32.81 fps - (348, 434)/1928x1080 crop]
                             2592x1944 [15.63 fps - (0, 0)/2592x1944 crop]
```

### 2. Hailo

```bash
sudo apt update && sudo apt full-upgrade -y
sudo apt install hailo-all
sudo reboot
hailortcli fw-control identify
```
full details on the hailo-setup can be found at [Hailo-8 board](../platform-bringup/ARCHITECTURE.md)
### 3. Detection
The hailo model-zoo comes with a built-in post-processing with the Hailo YOLOv8 model:

```bash
rpicam-hello -t 0 --post-process-file /usr/share/rpi-camera-assets/hailo_yolov8_inference.json \
  --lores-width 640 --lores-height 640
```

Hailo's example pipelines:

```bash
git clone https://github.com/hailo-ai/hailo-rpi5-examples.git
cd hailo-rpi5-examples
./install.sh
source setup_env.sh
python basic_pipelines/detection.py --input rpi
```

### 4. Remote viewing (stream to PC)

On the Pi (the Pi waits for the PC to connect):

```bash
rpicam-vid -t 0 -n --inline --listen \
  --width 1280 --height 720 --framerate 30 \
  --post-process-file /usr/share/rpi-camera-assets/hailo_yolov8_inference.json \
  --lores-width 640 --lores-height 640 \
  -o tcp://0.0.0.0:8888
```

On the PC:

```
ffplay -fflags nobuffer -flags low_delay -framedrop tcp://<PI_IP>:8888
```

Alternative: RealVNC Viewer to the Pi's IP, then run the preview command in a terminal inside the VNC desktop.
You can find the IP address of the pi by running:
```bash
hostname -I
```

## Sample streamimg outputs
These outputs where detected on live stream.
![Human hand and Bottle](../images/outputs/20261203_093555_grim.png)
find other outputs here: [detection samples](../images/outputs/) 

**Accidentally Learnt About SCP (Secure Copy Protocol) to transfer the files from the pi to my pc.**
SCP (Secure Copy Protocol) is a command-line tool used to securely transfer files and directories between computers over an SSH connection.

It works by establishing an SSH connection between the source and destination computers, allowing files to be transferred securely over the network.

I copied the `Pictures` folder from my Raspberry Pi to my Windows laptop using:

```powershell
scp -r ken@raspberrypi.local:/home/ken/Pictures C:\Users\kenne\Downloads\
```

**Breaking down the command:**
- `scp`: Initiates a secure file transfer.
- `-r`: Copies directories recursively, including their contents.
- `ken@raspberrypi.local`: Specifies the username and hostname of the remote computer.
- `/home/ken/Pictures`: Specifies the source directory on the Raspberry Pi.
- `C:\Users\kenne\Downloads\`: Specifies the destination directory on my laptop.

**Key takeaway:** SCP makes it possible to transfer files between computers over a network without needing a USB drive or physically accessing the remote computer.

## Problems encountered in this work

### 1. Terminal flooded with FPS output over SSH

**Cause:** There is no display over SSH, so the preview cannot open and the output spams the terminal.
**Fix:** Use `-n` (no preview), redirect output (`> /dev/null 2>&1`), or stream the video to the PC instead.

### 2. Pi forcefully shut down during streaming and inference (power)

**What happened:** The Pi shut down abruptly while running the camera stream and Hailo inference together.

**Likely cause (not yet confirmed):** Insufficient power. A Pi 5 with a Hailo module and camera under inference load draws much more than an idle Pi. Evidence pointing to power rather than heat:

- The shutdown was sudden, with no warning.
- The temperature at idle was a normal 43.9°C, and an active cooler was fitted.
- Because the SSH session was running over the **USB-C port** (USB gadget/Ethernet-over-USB, interface `usb0`), the Pi was powered from the PC's USB port, which cannot supply what a Pi 5 plus Hailo plus camera needs under load.

**yet to be verified:** `vcgencmd get_throttled`

**Recommended fix:**

- Power the Pi with the official **27W (5V/5A) Raspberry Pi 5 power supply**, Using a 12V charger worked but its not recommended since the voltage was significantly higher than the rated voltage.
- Do not use the USB-C port for both power and data for this setup.
- After running the camera and Hailo for several minutes, check:

```bash
vcgencmd get_throttled
```

| Value | Meaning |
|-------|---------|
| `0x0` | No problems since boot |
| ends in `1` or `5` (e.g. `0x50005`) | Under-voltage detected (power supply too weak) |
| `0x20000` / `0x80000` | Throttling or temperature limit hit (heat) |

This value resets on reboot, so check before restarting. Previous-boot logs can also help:

```bash
journalctl -b -1 | tail -50
dmesg | grep -i -E "voltage|undervolt|thermal"
```

### 3. Checking the cooler

- `cat /sys/class/thermal/cooling_device0/cur_state` and `fan1_input` both returned `0`. That is normal when the chip is below about 50°C, since the fan stays off.
- The fan was not confirmed working under load. The stress test (`stress-ng --cpu 4 --timeout 120s`) was started but the result was not recorded.


**Status:** Unresolved. Re-running the stress test

### 4. `hostname -I` returned nothing; no IP address

**Cause:** The Pi was not on Wi-Fi or Ethernet. `eth0` and `wlan0` were `NO-CARRIER`. The SSH session was running over the USB link (`usb0`), which only had an IPv6 link-local address at the time.

**How it was diagnosed:**

```bash
ip addr show
echo $SSH_CONNECTION
```

### 5. Wi-Fi connection failed: `802-11-wireless-security.key-mgmt: property is missing`

**Cause:** `nmcli device wifi connect` could not determine the security type.
**Fix:** Create the connection profile explicitly:

```bash
sudo nmcli connection add type wifi ifname wlan0 con-name <network name> ssid "<network name>" \
  wifi-sec.key-mgmt wpa-psk wifi-sec.psk "<PASSWORD>"
sudo nmcli connection up <network name>
```

### 6. `Secrets were required, but not provided`

**Cause:** The failed first attempt left behind a duplicate connection profile with the same name and no password. `connection up Conference` picked the broken one.
**Fix:** Delete the duplicates (`sudo nmcli connection delete Conference`, repeated) or bring up the good one by UUID:

```bash
sudo nmcli connection up uuid <UUID>
```

### 7. Confusion over IP addresses

After connecting, `hostname -I` showed two addresses:

- `10.12.194.1`: the Pi's address on the USB link (`usb0`), only valid while the USB cable is connected.
- `192.168.50.123`: the Pi's Wi-Fi address, used for SSH, VNC and the video stream from the PC.

## Useful commands

```bash
pkill rpicam-vid                # stop the stream
pkill -f detection.py           # stop the Hailo example
vcgencmd measure_temp           # temperature
vcgencmd get_throttled          # power / throttling flags
hostname -I                     # IP addresses
nmcli device status             # network interfaces
```
