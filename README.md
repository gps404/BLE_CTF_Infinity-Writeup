# BLE CTF Infinity: Writeup Scripts

Scripts for flags 4, 5 and 8 of [BLE CTF Infinity](https://github.com/hackgnar/ble_ctf_infinity) by hackgnar.

Full writeup (all 10 flags): https://blog.bi0s.in/2026/08/25/Hardware/BLE_CTF_Infinity_Writeup_BIOS/

| Script | Flag | What it does |
|---|---|---|
| `flag4.sh` | 4 | Brute-forces the 6-digit pairing passkey |
| `flag5_brute.sh` | 5 | Dictionary attack (rockyou) on the password handle |
| `flag8.sh` | 8 | Byte-sweep fuzzing of handle 0x002c, listening for the notification |

## Requirements
Linux with BlueZ (`gatttool`, `bluetoothctl`), a Bluetooth adapter, an ESP32 flashed with the CTF, and `rockyou.txt` for flag 5.

## Usage
1. Set `MAC` at the top of each script to your ESP32's address.
2. Navigate to the flag's server first (see the writeup).
3. Make the scripts executable:
   chmod +x flag4.sh flag5_brute.sh flag8.sh
4. Run the script, e.g. `./flag4.sh`.

## Disclaimer
For use against your own CTF hardware only.

