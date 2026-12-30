# T2-18 and T2-19 power review

**Decision — return for revision.** Keep the mode tables and battery conversion method. Hold battery capacity and regulator selection until the issues below are resolved.

Reviewed the received copy of `Payload_EPS_T18_T19.xlsx` dated 15 November against the 28 November Comms review and the +20 dBm project target. The original file is unchanged.

## Fix first

| Finding | Required change | Tasks |
| --- | --- | --- |
| Both T2-19 sheets return `#REF!` in B52:B56. | Restore B6:B11, B15:B16 and B24:B25 from one shared input table. Repair or remove the old comparison in B57. Verify B65:D67 on Nominal. | Power |
| Both T2-18 tables use +30 dBm. C78 uses 650 mA nominal and 700 mA maximum at 5.5 V. | Verify RFM98P versus RFM98PW on the actual part. Measure average and peak current at +20 dBm, with voltage and measurement point recorded. Do not scale the current by ten. | Radio and Power |
| T2-19 B19 repeats TX through a ten-minute pre-pass and a five-minute pass. The header timings imply 60 transmit events per collar. | Use five data transmissions and one request for the baseline. Account separately for approved pre-pass activity, retries, extra listening and the last minute. | Comms and Firmware |
| D24 says every six hours, which implies four fixes per day. | Use three daily fixes. Include failed attempts and time to timeout separately. | GNSS and Firmware |

## Verify the model

- **Slot fit, B62.** Compare each exchange with 5 s. The existing 15 s check can miss a collision. Data uses 2.466 + 1.000 + 1.155 + 0.379 = 5.000 s. Schedule uses 1.155 + 1.000 + 2.302 + 0.543 = 5.000 s. Verify turnaround and clock drift on hardware.
- **One complete pass.** TX airtime is 13.485 s. Replies occupy 8.077 s. Receiver power also depends on when listening starts and ends. The review leaves 90-300 s unspecified. Ask Comms for the actual state during each interval.
- **Power rails, B67, B78 and B89.** Confirm the radio input path for RX, TX and sleep. The workbook assumes 3.3 V for RX and sleep and 5.5 V for TX. Apply the matching efficiency to each mode. C79 and C80 mix currents at different voltages. Use separate rail peaks and verify battery current at minimum operating voltage.
- **Sleep, C87.** The MCU entry disables the real-time clock. Budget the actual wake source and measure the complete sleeping board, including leakage and battery sensing.
- **GNSS, C11, C22 and C33.** Account for the I/O supply called out in E22. Separate the 100 mA inrush peak from sustained operation. Confirm the actual boot duration.
- **Prediction, B28 and C44.** The input says seconds per day but the formula multiplies by passes per day. Choose one basis. Count real boots separately from sleep wake-ups.
- **Timing, B22 and D48.** Flag any overlap before clipping idle time to zero. Verify that all non-overlapping states total 86,400 seconds per day and sleep is nonnegative.
- **Battery conversion, B32:B36.** Replace provisional efficiencies, overhead and voltage with the chosen hardware values. Keep the 25% energy margin explicit and apply it once. Report both raw and margined Wh/day.

## Accept when

Both cases recalculate without errors from the same schedule. Demonstrate zero passes, one full pass, a missed reply and a GNSS timeout. Attach a battery current trace and the agreed autonomy target. Record usable capacity and reserve before selecting a cell.

Sources include the received workbook, tabs T2-18 Modes, T2-18 Nominal, T2-19 Framework and T2-19 Nominal. Comms mission review, 28 November, pp. 5-9.
