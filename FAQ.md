# FAQ

## Will Felucca support Bluetooth (BLE) MIDI?

No, and it will not in the future either. The FM-1's Bluetooth runs only on the chip vendor's closed-source
libraries, which cannot be shipped in GPL-3.0 firmware, and there is no open Bluetooth stack for this chip. The
stack would also need more RAM than Felucca has left, and its radio interrupts would cause audio dropouts.

To play Felucca without a computer, use:

- **USB MIDI**: Felucca is a class-compliant USB MIDI device, so a phone or tablet can play it over a USB cable.
- **TRS MIDI IN**: a keyboard's MIDI out through a TRS adapter, or a Bluetooth-MIDI-to-TRS adapter if you want
  wireless.
