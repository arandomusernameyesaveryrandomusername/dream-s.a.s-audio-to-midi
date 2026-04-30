# dream-s.a.s-audio-to-midi
WoW Soperano midi extractor thing


🛠️ DREAM S.A.S. Header Specification (Reverse-Engineered)

The DREAM S.A.S. format is a binary container used by the SAM5504 series DSPs for karaoke and MIDI playback. The header is located at the start of the file and dictates global hardware state before the bitstream begins.
Byte-Level Map
Offset	Field Name	Data Type	Description
0x00	DataStart	uint8	Pointer to the start of the audio/event bitstream. (e.g., 0x30 or 0x37).
0x02	TimeBase	uint8	Hardware Ticks Per Beat (PPQ). Common values: 0x60 (96) or 0x61 (97).
0x04	GlobalConfig	int8	Signed byte for global hardware configuration.
0x06	InitBank	uint16	Initial instrument bank select.
0x08	Transpose	uint8	Global Pitch Offset. Biased around 0x40 (64). Result = Value - 64.
Key Logic for Implementation

    Bitstream Alignment:
    The byte at Offset 0x00 is the critical "ripping" point. Any data before this index is metadata; the bitstream (Program Changes 1111 and Note Events 1000) begins exactly at this offset.

    Clock Synchronization:
    The TimeBase at Offset 0x02 is used to scale the duration nibble in note events. If the AI is targeting General MIDI (96 PPQ), the scaling factor is 96/TimeBase.

    Pitch Bias:
    The S.A.S. format uses relative pitch deltas, but the starting point of the pitch accumulator for all 16 channels must be initialized to 60 + (Byte[0x08] - 64) to ensure the song plays in the intended key.

    Hardware Targeting:
    This format specifically targets the DREAM SAM series wavetable synthesis, meaning instrument IDs above 127 represent variation banks rather than standard GM programs.
