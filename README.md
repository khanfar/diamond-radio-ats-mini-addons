# Diamond Radio ATS Mini Add-ons

Optional binary companions for the Diamond Radio ATS Mini dual-boot system. Install an add-on into the OTA slot that does **not** contain Diamond Radio, then open **ADD-ONS** in the Diamond Radio menu to launch it. The receiver and boot manager remain separate.

## Available add-ons

- **Internet Radio 1.1.1** — Internet audio stations, language groups, favorites, and custom stations for 16 MB and 8 MB receivers. Uses the Espressif MP3 decoder, preserves decoded audio under buffer backpressure, opens directly through an authorized add-on launch, and shows the local FM output frequency.
- **Internet TV 1.0.10 — test release** — Internet TV and FM audio output for 16 MB receivers. Starts at 67.5 MHz and retains a manually selected carrier across station switches. Audio underruns and video pauses remain known limitations.
- **IP Camera 1.0.1 — test release** — a separate video-only MJPEG/H.264 camera companion for 16 MB receivers. Includes persistent editable settings, a QWERTY on-screen keyboard, stream-path presets, and a visible BACK TO DIAMOND action. No camera credentials are included.

## Requirements

- Diamond Dual Boot v2.4 or later is recommended. It reads the add-on names, versions, hardware packages, and verification metadata dynamically from the official catalog. Compatible future catalog entries appear without a manager update for each new add-on.
- Dual Boot v2.3 continues to show the three legacy Radio, TV, and Camera choices; v2.2 supports the legacy Radio and TV choices.
- A Diamond Radio receiver firmware that includes the **ADD-ONS** menu.
- Wi-Fi Internet access for streaming. Add-ons are not standalone receiver firmware and must be launched from Diamond Radio.

The v1.0.4 release contains Dual Boot manager v2.4 for 16 MB and 8 MB hardware plus the current add-on packages. The manager's OTA version chooser now includes BACK, which returns without downloading or installing. The same manager update is included in the current ATS Mini website dual-boot package. Manager v2.4 retains slot protection, complete SHA-256 verification, companion identity/ABI/manifest/CRC checks, and support for both older and current ESP-IDF application descriptors.

## Install with Diamond Dual Boot

1. Configure Wi-Fi in Diamond Dual Boot **SETTINGS → WIFI SETUP**.
2. Open **SETTINGS → INSTALL ADD-ONS**.
3. Select an add-on and the destination slot. The manager selects the slot opposite Diamond by default and protects the Diamond slot.
4. Wait for download and verification, then boot Diamond Radio and open **ADD-ONS**.

The manager checks the hardware flash size, selects a compatible package, verifies the complete download and companion identity, and preserves the other slot.

## Manual installation

Download the appropriate app-only binary from **Releases**, then use the ATS Mini page at <https://diamondradio.web.app/atsmini.html> or the Diamond Radio ATS Mini Offline Tool to install it into the slot that does not contain Diamond Radio. Use the 8 MB package only on 8 MB hardware and the 16 MB package only on 16 MB hardware. Do not flash an add-on over the factory boot-manager partition.

Only one add-on occupies the companion slot at a time. Installing another add-on into that slot replaces the previous companion, not Diamond Radio.

## Companion projects

- [Diamond Radio ATS Mini firmware](https://github.com/khanfar/diamond-radio-ats-mini)
- [Diamond Radio ATS Mini Offline Tool](https://github.com/khanfar/diamond-radio-ats-mini-offline-tool)
- [Diamond Radio ATS-25 firmware](https://github.com/khanfar/DiamondRadio)
- [Diamond Radio ATS-25 Offline Tool](https://github.com/khanfar/diamond-radio-ats25-offline-tool)
- [Diamond Radio ATS-25 USB PC Control](https://github.com/khanfar/diamond-radio-ats25-pc-control)

## Community

- Telegram: <https://t.me/+aftBqV_qRMlkZDVi>
- Facebook: <https://www.facebook.com/share/g/1EpCchUdzj/>
- YouTube: <https://www.youtube.com/@DiamondRadioOfficial>

## Distribution and licenses

Diamond-specific modifications are closed-source freeware. Unmodified binaries may be used and redistributed free of charge under `DIAMOND_FREEWARE_NOTICE.txt`. Upstream and third-party components retain their own licenses; see the included notices and `THIRD_PARTY_LICENSES`.
