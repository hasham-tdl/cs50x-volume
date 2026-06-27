# Volume — WAV Audio Scaler in C

**Scale the volume of a WAV audio file by a floating-point factor by directly manipulating the 16-bit PCM audio samples.**

## What It Does

Copies the 44-byte WAV header verbatim from input to output, then reads each 16-bit audio sample (`int16_t`), multiplies it by the given factor, and writes it to the output file.

```bash
./volume input.wav output.wav 2.0    # double the volume
./volume input.wav output.wav 0.5    # halve the volume
```

## Tech Stack

`C` · `stdint.h` · Binary file I/O · WAV format (PCM 16-bit)

## The Hard Part

Using `int16_t` (signed 16-bit integer) instead of `char` or `int` is critical — WAV PCM samples are signed 16-bit values, so reading them as bytes would misinterpret negative amplitudes. The header must be copied as raw bytes (`uint8_t`) without interpretation, while samples are read as `int16_t` for arithmetic.

## How to Run

```bash
make volume
./volume input.wav output.wav 2.0
```

---
*CS50x — Week 4: Memory*
