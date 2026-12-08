# AT reply catalog

Real AT command replies from cellular modems, one JSON object per line, grouped
as `<command>/<make>/<model>/<firmware>.jsonl`. They are meant as fixtures for
AT reply parsers.

Each reply is as the modem sent it, with these changes:

- Tracking area codes, cell identities and physical cell IDs are **synthetic**.
  A synthetic value has the same shape as the real one: the same number base,
  the same number of characters and the same letter case, so every line has
  its original length and every column is where the modem put it. The same
  real value always maps to the same synthetic value, so a `!GSTATUS` reply
  and the `!LTEINFO` reply polled with it still agree.
  `SYNTHETIC_VALUES.json` lists every synthetic value used: `values` by kind,
  and `printed` each replacement exactly as it appears in a reply.
- "No value" markers (`0`, `FFFFFFFF`, `4294967295`, `---`) are as the modem
  printed them.
- PLMN, band, bandwidth, channel numbers and signal values are real.
- Commands whose text carries a password (`AT!ENTERCND`) are not included.

Fields: `command`, `reply_raw`, `reply_fidelity` (`bytes`, `lines-joined-lf` or
`rendered`: how much of the wire format the source kept), `result`, `make`,
`model`, `firmware`, `chipset`, `carrier_profile`, `rat`, `captured_date`,
`paired_with` (ids of replies polled in the same cycle), `seen` (how many
captured replies differ from this one only in time, temperature or signal
values).
