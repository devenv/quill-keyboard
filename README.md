# Quill ZMK Firmware

ZMK firmware configuration for the Quill 2-button BLE keyboard.

## Hardware

- **Board:** Seeed XIAO nRF52840
- **Buttons:** 2x momentary push buttons
  - Button A → D2
  - Button B → D3

## Button Layout

### Button A
- **Tap:** Enter
- **Double-tap:** Backspace
- **Hold (500ms):** Alt+Ctrl modifier
- **Hold A → Tap B:** Ctrl+Backspace

### Button B
- **Tap:** Enter
- **Double-tap:** Backspace
- **Hold (500ms):** Layer toggle (for combos)
- **Hold B → Tap A:** Ctrl+Backspace

## Building Firmware

### Option 1: GitHub Actions (Recommended)

1. **Fork or push this repo to GitHub**
2. **GitHub Actions will auto-build** on every push
3. **Download the firmware:**
   - Go to the "Actions" tab
   - Click on the latest successful build
   - Download `quill-firmware` artifact
   - Extract `quill.uf2`

### Option 2: Local Build (Advanced)

Requires: Docker or native Zephyr SDK

```bash
# Install west
pip3 install west

# Initialize workspace
west init -l config/
west update

# Build
west build -s zmk/app -b seeeduino_xiao_ble -- -DSHIELD=quill -DZMK_CONFIG="$(pwd)/config"

# Firmware will be at: build/zephyr/zmk.uf2
```

## Flashing

1. **Enter bootloader mode:**
   - Double-tap the reset button on XIAO
   - Orange LED should pulse
   - A USB drive named "XIAO-SENSE" appears

2. **Flash firmware:**
   - Drag `quill.uf2` onto the USB drive
   - Board will reset automatically

3. **Pair via Bluetooth:**
   - Open Bluetooth settings
   - Look for "Quill Keyboard"
   - Pair and connect

## File Structure

```
quill-config/
├── build.yaml                    # Build targets
├── config/
│   └── west.yml                 # ZMK module config
├── boards/
│   └── shields/
│       └── quill/
│           ├── Kconfig.shield   # Shield config
│           ├── Kconfig.defconfig # Default config
│           ├── quill.overlay    # Hardware pin mapping
│           ├── quill.conf       # Firmware settings
│           └── quill.keymap     # Key behaviors
└── .github/
    └── workflows/
        └── build.yml            # GitHub Actions build
```

## Troubleshooting

### Build fails
- Check that all files are in the correct directories
- Verify `west.yml` points to ZMK main branch
- Check GitHub Actions logs for specific errors

### Buttons don't work
- Verify wiring: D2 and D3 to button, other leg to GND
- Check `quill.overlay` GPIO pins match your wiring
- Flash a test firmware to verify hardware

### Modifiers stuck
- This shouldn't happen with ZMK (unlike Arduino firmware!)
- If it does, check keymap for syntax errors
- Verify you're using official ZMK builds

### Can't pair
- Forget device in Bluetooth settings
- Reflash firmware
- Press reset button to restart advertising

## Customization

Edit `boards/shields/quill/quill.keymap` to change:
- Tap/hold timing (`tapping-term-ms`, `quick-tap-ms`)
- Key assignments
- Add more layers
- Add macros

After editing, commit and push to GitHub. Actions will rebuild automatically.

## References

- [ZMK Documentation](https://zmk.dev/docs)
- [ZMK Behaviors](https://zmk.dev/docs/behaviors)
- [XIAO nRF52840 Pinout](https://wiki.seeedstudio.com/XIAO_BLE/)
