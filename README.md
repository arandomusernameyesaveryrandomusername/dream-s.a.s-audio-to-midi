# dream-s.a.s-audio-to-midi

# DREAM S.A.S. (v2) Technical Specification

This document details the reverse-engineered header format for the **DREAM SAM S.A.S.** binary container, utilized by the **SAM5504** series DSPs for high-performance karaoke and MIDI playback.

---

## 1. Header Structure
The header is 16–64 bytes long and defines the global hardware environment before the event bitstream begins.

| Offset | Field Name      | Data Type | Description |
| :---   | :---            | :---      | :--- |
| **0x00** | `DataStart`     | `uint8`   | Pointer/Index where the event bitstream starts. |
| **0x02** | `TimeBase`      | `uint8`   | Hardware Ticks Per Beat (PPQ). (Common: `0x60`, `0x61`). |
| **0x04** | `GlobalConfig`  | `int8`    | Signed byte for global hardware flags/settings. |
| **0x06** | `InitBank`      | `uint16`  | Initial instrument bank select for hardware initialization. |
| **0x08** | `Transpose`     | `uint8`   | **Global Pitch Offset.** Biased around `0x40` (64). |

---

## 2. Implementation Logic

### A. Bitstream Alignment
The byte at `Offset 0x00` is the critical entry point. The parsing engine must skip all bytes prior to this index. The subsequent data is a **nibble-aligned** (4-bit) bitstream.

### B. Clock Scaling
To convert to a standard MIDI Timebase (e.g., 96 PPQ), use the following ratio:
- **Scaling Factor** = $96 / \text{TimeBase}$
- Apply this factor to the `duration` nibble found in `1000` (Note) events.

### C. Pitch Initialization (Global Transpose)
The S.A.S. format uses relative pitch deltas. To ensure the song plays in the correct key, the pitch accumulator for every channel must be initialized using the bias from `Offset 0x08`:
- **Starting Pitch** = $60 + (\text{Header}[0x08] - 64)$

### D. Extended Instrument Mapping
DREAM SAM uses extended addressing for wavetable synthesis.
- **IDs 0-127**: Standard General MIDI mapping.
- **IDs 128-255**: Variation/Extended banks (Base Instrument + 128).

---

## 3. Parsing Protocol
1. **Seek** to `DataStart`.
2. **Read** 4-bit nibbles.
3. **If `1111`**: Process as **Program Change** (16 bits total).
4. **If `1000`**: Process as **Note Event** (16 bits total).
5. **Else**: Advance pointer by **4 bits** and retry pattern match.

---

This project is meant to be the first actual attempt to reverse engineer the wow soperano 10 audio format.
This aims to convert the propietary **sglist.dat** to all its equivalent midi files.
