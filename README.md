# HA IR Blaster

ESPHome firmware for an M5Stack AtomS3 Lite + Mini IR Unit, integrated with Home Assistant to control an Optoma HD142X projector.

## Hardware

- [M5Stack AtomS3 Lite](https://shop.m5stack.com/products/atoms3-lite-esp32s3-dev-kit) (ESP32-S3)
- [M5Stack Mini Infrared Emitter & Receiver Unit](https://shop.m5stack.com/products/mini-infrared-emitter-receiver-unit) connected via Grove cable to PORT.A
  - G1 (GPIO1) = IR Receiver (IN)
  - G2 (GPIO2) = IR Transmitter (OUT)

## Setup

### Prerequisites

- [ESPHome CLI](https://esphome.io/guides/installing_esphome) installed locally
- Home Assistant with the [ESPHome add-on](https://esphome.io/guides/getting_started_hassio) installed
- The AtomS3 connected to your computer via USB-C for initial flashing

### 1. Configure secrets

Create a `secrets.yaml` file in this directory (it is gitignored) based on `secrets.yaml.example`:

```yaml
wifi_ssid: "Your WiFi SSID"
wifi_password: "your_wifi_password"
ap_password: "your_ap_fallback_password"
api_encryption_key: "your_api_encryption_key"
ota_password: "your_ota_password"
```

- **`ap_password`** — password for the fallback WiFi hotspot the device creates if it can't reach your main WiFi. Pick any string (min 8 characters).
- **`ota_password`** — protects over-the-air firmware updates. Pick any string.
- **`api_encryption_key`** — generate one with:
  ```bash
  python3 generate_esphome_key.py
  ```

### 2. Flash via USB

Put the AtomS3 into bootloader mode:
1. Hold the **large main button** (BOOT)
2. While holding, press and hold the **small side button** (RST) for 2 seconds
3. Release both buttons — the LED should turn green

Then flash:

```bash
esphome run projector-ir-blaster.yaml --device /dev/ttyACM0
```

When prompted, choose **serial** (not OTA).

For all subsequent updates, flash OTA (no USB needed):

```bash
esphome run projector-ir-blaster.yaml
```

### 3. Add to Home Assistant

Once the device is on WiFi, Home Assistant will auto-discover it. Accept the prompt to add it, and a **Projector** switch entity will appear.

## Verifying IR codes

The receiver runs in `dump: all` mode, so you can verify the IR codes by pointing your existing projector remote at the AtomS3 and checking the ESPHome device logs. You should see output like:

```
NEC: address=0xCD32, command=0xFD02
```

The power codes for the Optoma HD142X are:

| Function  | Address  | Command  |
|-----------|----------|----------|
| Power ON  | `0xCD32` | `0xFD02` |
| Power OFF | `0xCD32` | `0xD12E` |

If the logged codes differ from the config, update `projector-ir-blaster.yaml` and reflash OTA.

## Positioning

The Mini IR Unit has a limited range and narrow beam angle. The AtomS3 must be positioned with the emitter LED aimed directly at the projector's IR sensor window. Test positioning by toggling the switch in HA — if the projector doesn't respond, move the device closer or adjust the aim.

## Usage

The Projector switch entity in Home Assistant controls power:
- **On** → sends discrete Power ON IR code
- **Off** → sends the Power OFF IR code twice with a 1 second gap (the HD142X requires a confirmation press)

State is optimistic (the projector doesn't report its state back), so Home Assistant assumes the command succeeded.
