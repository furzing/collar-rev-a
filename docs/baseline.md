# Rev A design inputs

## Mission inputs

| Item | Value | Source |
| --- | --- | --- |
| Collar transmit target | +20 dBm. Confirm measurement point and tolerance. | Project lead |
| LoRa | Single channel, SF12, 125 kHz, coding rate 4/5 | 28 Nov Comms mission review, p. 5 |
| Position data | Three fixes per day. Store five daily records. Agree an overflow rule before deleting any day. | Review pp. 5, 9 |
| Daily packet | 55 bytes. Security 11, daily header 7, fixes 30, health 7. | Review p. 7 |
| Health fields | Battery mV, state of charge, state of health, temperature, reset and flags | Review p. 7 |
| Pass | Five data rounds followed by a request round. Each round gives C1, C2 and C3 five seconds each. | Review pp. 5-8 |
| Schedule | Final 60 seconds reserved for NPSR. Confirm who listens and when. | Review pp. 5-6 |

A 360-second pass is an example. Confirm contacts per day, short passes, startup, timeouts and retries before calculating endurance. Comms still needs to confirm the channel. The overview on p. 2 says 433 MHz. COM CDR v2.5 section 4.6 uses 435.3 MHz.

## Proposed board

Payload CDR v0.1 identifies the STM32L476RGT6, SAM-M10Q and RFM98PW. Verify exact parts and packages before release. Start with a protected single-cell LiPo candidate, a 3.3 V logic supply and independent switching for GNSS and radio. Select the radio supply after measurements. Capacity, charging, solar, release interface and stack-up are open.

Use the Decisions tab in [engineering.xlsx](engineering.xlsx) for D1-D9. Record evidence and the agreed answer in the same change as any affected diagram, schematic or test.
