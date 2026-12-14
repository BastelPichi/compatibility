# Xiaomi 6 Ultra / 6 Max — ST-Link CFW

ESC MCU: **LKS32MC071** (Brightway). No SHFW / SHU. Patch with [bw-patcher](https://bw-patcher.streamlit.app/), dump/flash with [stlink-lks32](https://dnandha.github.io/stlink-lks32/).

You do **not** need to change the serial number (SN). Use the dump as-is in the patcher.

## Steps

1. Hook up an ST-Link V2 to the controller SWD pads (**SWDIO / SWCLK / GND / 3.3V**). On **6 Ultra / 6 Max** those pads are silkscreen-labeled on the board. General SWD wiring example (3 Lite photo from stlink-lks32):

   ![SWD pinout](https://dnandha.github.io/stlink-lks32/swd_pinout.png)

   Full hookup notes: [stlink-lks32](https://dnandha.github.io/stlink-lks32/).

2. Install Python + `pyocd`, and download the LKS07x pack:  
   [Linko.LKS07x.1.1.7.pack](https://dnandha.github.io/stlink-lks32/Linko.LKS07x.1.1.7.pack)

3. Dump 128 KiB flash:

```bash
python -m pyocd cmd -c savemem 0 0x20000 mcu_fw.bin --pack Linko.LKS07x.1.1.7.pack --target lks32mc071cbt8
```

4. Open [Brightway Firmware Patcher](https://bw-patcher.streamlit.app/), upload `mcu_fw.bin`, apply patches (e.g. SLS / SLD / MSS / RSOB), download the patched file.

5. Flash the patched image:

```bash
python -m pyocd load mcu_fw_patched.bin --pack Linko.LKS07x.1.1.7.pack --target lks32mc071cbt8
```

(Use whatever filename you downloaded from the patcher.)

## Notes

- Same flow for **6 Ultra** (`cross`) and **6 Max**. Fulldumps share the `LKS071BT0006` stamp; bw-patcher detects them as `mi6ultra`.
- Anti-theft / readout protection must be off for a clean dump (stock dumps we have end with `0xFFFFFFFF` at the last word).
- More background: [stlink-lks32 on GitHub](https://github.com/dnandha/stlink-lks32/), [bw-patcher](https://github.com/scooterteam/bw-patcher).
