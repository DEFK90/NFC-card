# Battery-Free NFC Smart Business Card

This is a custom NFC business card I designed in KiCad that runs completely without a battery. it matches the standard credit card size and uses wireless energy harvesting from a phone's NFC reader to light up an onboard LED and share my link or contact info whenever someone taps it.

# How It Works
- **No Battery Needed:** When you tap an NFC-enabled phone to the card, the `ST25DV04K-IER8C3` chip harvests power directly from the phone's RF field through its `V_EH` pin to light up an indicator LED.
- **Credit Card Dimensions:** Cut to `85.6 mm × 54.0 mm` with rounded corners (`Edge.Cuts`) so it fits right into a normal wallet.
- **Onboard Spiral Antenna:** Instead of a separate wire coil, the 13.56 MHz antenna is routed directly as a copper spiral on the front and back layers (`F.Cu` and `B.Cu`) and hooked up to `AC0` and `AC1`.
- **Ready for Fab:** The schematic passes ERC with zero errors, and all Gerber (`.gbr`) and drill (`.drl`) files are generated and ready to send to a board house.

# Parts List

| Part | Component | Footprint | Qty 
| `U1` | `ST25DV04K-IER8C3` | `DFN-8-1EP_3x2mm_P0.5mm` | 1 
| `R1` | Current-Limiting Resistor | `0805` (`2012Metric`) | 1 
| `D1` | Indicator LED | `0805` (`2012Metric`) | 1 
| `J1` | `Conn_01x02_Pin` | `PinHeader_1x02_P2.54mm` | 1 

## What's in This Repo
- `NFC card for hackclub.kicad_sch` — Schematic
- `NFC card for hackclub.kicad_pcb` — Routed PCB layout
- `*.gbr` / `*.drl` / `*.gbrjob` — Gerber 

## Building & Using It
1. **Check the Design:** Open `NFC card for hackclub.kicad_pro` in KiCad to inspect the schematic, look over the routing, or press `Alt+3` to view the board in 3D.
2. **Order the PCB:** Zip up the `.gbr`, `.drl`, and `.gbrjob` files (leave out any `.lck` lock files) and upload the zip to your preferred PCB manufacturer.
3. **Solder & Program:** Solder `U1`, `R1`, and `D1` onto the board (double-checking the LED direction), then tap the card to a phone running an app like NFC Tools to write your URL or contact card.
