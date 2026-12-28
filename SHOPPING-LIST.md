# PoemBot ESP32 port: shopping list

Prototype: replace the Raspberry Pi with an ESP32 development board and use four labeled momentary buttons to print preset order receipts. A 3D-printed enclosure will hold the printer and controls. No custom PCB is needed for the first prototype.

Prices checked 2026-12-28 in USD, before shipping and taxes. Availability and prices may change; this is a proposed bill of materials, not an order.

| Qty | Part | Unit price | Subtotal | Notes |
| ---: | --- | ---: | ---: | --- |
| 1 | [ElectroDragon IDO1007 mini thermal receipt printer, TTL serial 5–9 V](https://www.electrodragon.com/product/mini-thermal-receipt-printer-serial-5v/) | $24.00 | $24.00 | 3.3–5 V logic; includes power/data cables and one paper roll. Replacement candidate for discontinued Adafruit #597. |
| 1 | [MG Electronics SPS-054000D regulated 5 V / 4 A wall adapter](https://www.jameco.com/z/LFS054000D-8AS-OpenPeak-5VDC-4-A-Switching-Wall-Adapter-Power-Supply_2135451.html) | $9.00 | $9.00 | Closeout price. Listing describes a 5.5 × 2.1 mm center-positive output but calls it female; verify physical mating and polarity before ordering. |
| 1 | [Female 5.5 × 2.1 mm DC barrel pigtail, 18 AWG](https://www.cableleader.com/1ft-dc-power-cable-pigtail-female-plug.html) | $0.93 | $0.93 | For low-voltage power wiring, if it mates with the selected adapter. |
| 4 | [Adafruit 24 mm screw-mount momentary arcade button](https://www.adafruit.com/product/3430) | $2.50 | $10.00 | Four independently labeled switches; LEDs optional. |
| 1 | [Adafruit female/male jumper wire pack](https://www.adafruit.com/product/1954) | $1.95 | $1.95 | Signal wiring, not printer power wiring. |
| 1 lot | Hookup wire, heat-shrink, suitable connectors, enclosure screws | $5–10 | $5–10 | Estimate. Optional [0.11-inch quick-connect switch leads](https://www.adafruit.com/product/1152), $4.95 per ten pairs, if not soldering. Confirm tab fit. |
| 1 | Existing ESP32 development board | $0 | $0 | Verify model, GPIO and power input. |
| 1 | 3D-printed enclosure | — | — | Filament use excluded from estimate. |

**Estimated parts subtotal: $50.88–55.88**, before shipping and tax, assuming the closeout adapter and matching connector. A documented alternative is [Triad Magnetics WSX050-4000](https://www.digikey.com/en/products/detail/triad-magnetics/WSX050-4000/6165628), a 5 V / 4 A supply with interchangeable AC plugs; check price and stock.

The printer accepts 57.5 ± 0.5 mm thermal paper with a maximum roll diameter of 23 mm and a minimum core diameter of 13 mm, according to the supplier. Use the included roll for the first prototype; do not buy full-size POS rolls without checking the diameter.

## Basic connections and prototype acceptance

- Power the printer directly from a regulated 5 V supply using adequately rated wiring and connectors. Do not power the thermal head through the ESP32 or signal jumpers.
- Power the ESP32 from a supported input on the specific development board, with common ground between controller and printer. Do not apply external board power and USB power simultaneously unless the board explicitly supports it.
- Drive printer RX from a hardware UART using 3.3 V logic. Check the replacement's pinout and self-test page for baud rate; the original PoemBot used 19200. Verify any printer TX/status voltage before connecting it to ESP32 RX. Do not connect RS-232 electrical levels directly.
- Wire normally open buttons to GPIO and ground with internal pull-ups. Debounce and trigger once per press; no repeat while held. Test the [Adafruit Arduino thermal printer library](https://github.com/adafruit/Adafruit-Thermal-Printer-Library) with the exact printer.
- First print a plain-text test, then a sample receipt from each button, including rapid and held presses. No network or clock is required for basic preset printing.
- Measure the received printer, buttons, development board and cables before designing the enclosure. Leave access to the paper door and feed button, clearance for the mounting clips, and strain relief for low-voltage wiring.

Sources: [original PoemBot code](poembot.py), [ElectroDragon technical notes](https://w2.electrodragon.com/Board-dat/IDO/IDO1007-dat/IDO1007-dat.md), [Adafruit serial printer wiring guide](https://learn.adafruit.com/mini-thermal-receipt-printer/making-connections), [ESP32 Arduino serial documentation](https://docs.espressif.com/projects/arduino-esp32/en/latest/libraries/serial.html).
