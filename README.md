# Suckyducky 🦆💻

**Suckyducky** is a modular, programmable USB device inspired by the classic Rubber Ducky. True to its name, it’s small, unassuming, and “sucks” in attention with its clever automation capabilities. Designed for ethical research, accessibility testing, and personal automation, Suckyducky is built to be safe, auditable, and highly customizable.

---

## Features

- **USB HID Automation** – Emulate keyboard input to automate repetitive tasks or testing scenarios.
- **Modular Payload System** – Store payloads on a removable microSD card or USB configuration file.
- **Safety Lock** – Physical switch prevents accidental execution of payloads.
- **Optional Wireless Module** – Add BLE or Wi-Fi connectivity for safe configuration and updates.
- **LED Status Indicators** – Visual feedback for device activity.
- **Compact & Customizable Enclosure** – 3D-printed case designed for durability and style.
- **Open Hardware & Firmware** – Full KiCad schematics, PCB layout, and firmware included.

---

## Technical Specs

- **MCU:** MK20DX128 / Teensy 3.x compatible  
- **Interfaces:** USB (HID), optional SPI/I²C, UART for debugging  
- **Memory/Storage:** Microcontroller flash + optional microSD for payloads  
- **Power:** USB 5V, optional battery for untethered operation  
- **Enclosure:** 3D-printed two-part snap fit, includes config switch and LED

---

## Bill of Materials (Example)

| Component                  | Quantity | Notes |
|----------------------------|----------|-------|
| MK20DX128 / Teensy 3.x     | 1        | MCU core board |
| USB Type-A connector       | 1        | Pre-assembled or breakout |
| MicroSD card holder        | 1        | Optional, for payload storage |
| Status LED                 | 1        | SMD or through-hole |
| Push button / slide switch | 1        | Config safety lock |
| Passive components         | As needed | Resistors, capacitors |
| PCB                        | 1        | Custom 2-layer design |
| 3D-printed enclosure       | 1 set    | PLA/ABS, customizable |

---

## Project Idea Behind the Name

Like a little rubber duck floating innocently in your desk drawer, **Suckyducky** hides powerful functionality in a compact, playful form. It “sucks” in your repetitive tasks and automates them effortlessly, making it a cheeky, memorable tool for tech enthusiasts and ethical testers alike.

---

## Files Included

- **`hardware/`** – KiCad schematics (`.kicad_sch`), PCB layout (`.kicad_pcb`), Gerbers  
- **`case/`** – 3D models (`.stl`) for enclosure  
- **`firmware/`** – Fully documented source code, ready to flash  
- **`docs/`** – Build instructions, testing checklist, and usage guide  
- **`bom.csv`** – Bill of materials with approximate costs  

---

## Usage

1. Flash the firmware onto your Suckyducky MCU.  
2. Insert payloads into the microSD card or load via USB configuration file.  
3. Toggle the safety switch, plug into a consenting device, and watch Suckyducky automate tasks.  
4. Check LED indicators for activity status.  

> ⚠️ **Important:** Use only on devices you own or have explicit permission to test. Suckyducky is designed for ethical, educational, and automation purposes only.

---

## Roadmap

- Signed and encrypted payload support  
- Battery operation and sleep modes  
- Wireless OTA configuration with secure pairing  
- Additional scripting support for advanced automation

---

## License

Open-source hardware and firmware under the **MIT License**.  

---

**Suckyducky** — tiny, playful, and surprisingly powerful. 🦆💻
