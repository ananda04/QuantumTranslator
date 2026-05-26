# AWG DSL Translator for SCPI-Based Arbitrary Waveform Generation

## Overview

This project is a custom domain-specific language (DSL) translator designed for controlling arbitrary waveform generators (AWGs) through SCPI commands, that will control a quantum computer in the Duke Quantum Center (DQC). The system translates human-readable waveform descriptions into low-level SCPI instructions compatible with instruments such as the Keysight M8190A Arbitrary Waveform Generator and related AWG platforms.

The translator supports:

- Standard waveform generation
- Arbitrary waveform synthesis
- Signal arithmetic and waveform composition
- SCPI command generation
- Offline caching and replay of experiments
- Visualization and debugging of generated signals

The long-term goal of the project is to provide a lightweight signal programming framework to be able to control the M8190A Arbitrary Waveform Generator that controls the placement of ions in a trapped ion quantum computer.

# Motivation

Modern AWG workflows often require manually constructing waveform memory buffers or writing verbose SCPI command sequences.

This project aims to simplify that process through a compact, programmable signal description language optimized for:

- Quantum control experiments
- RF experimentation
- Rapid signal prototyping
- Automated lab instrumentation
- Embedded waveform synthesis research
---

# Architecture
The compiler pipeline follows four major stages:

```mermaid
graph TD;
    DSL_Input[DSL Input] --> Parser
    Parser --> Waveform_Generation[Waveform Generation]
    Waveform_Generation --> SCPI_Generation[SCPI Generation]
    SCPI_Generation --> AWG_Instrument[AWG Instrument]
```

---

# Writing DSL Programs
To write a specific DSL command, the user can make a `.awg` file.

---

# Standard Waveform Format

```text
<WAVEFORM_TYPE>-<FREQUENCY>-<AMPLITUDE>-<OFFSET>[-<PHASE>]
```

## Example

```text
SINE-1e6-1-0
TRI-2e6-0.5-0
```

---

# Arbitrary Waveform Format

For arbitrary waveforms, an `ARB` flag must be added to the front to specify the waveform type.

```text
ARB-<WAVEFORM_TYPE>-<FREQUENCY>-<AMPLITUDE>-<OFFSET>[-<PHASE>]
```

## Example

```text
ARB-SINE-1e6-1-0-0
```

---

# Waveform Arithmetic

To add/mult/div/subtract two arbitrary waveforms, the DSL supports the following operations:

| Operator | Description |
|---|---|
| `+` | Addition |
| `-` | Subtraction |
| `*` | Multiplication |
| `/` | Division |
| `||` | Concatenation |

---

# Example Composite Expression

```text
ARB-SINE-1kHz-1V-0V#+#ARB-TRI-500Hz-0.5V-0V
```

This expression:
1. Generates two independent waveforms
2. Combines them through waveform arithmetic
3. Normalizes the final signal
4. Converts the waveform into DAC-compatible values
5. Generates SCPI commands for upload to the AWG

---

# Running a DSL Program

To run any file, execute the two commands `compileFile()` and `run_scpi_file()` in this order.

An example file `runFile.py` is provided.

```python
scpi = compileFile(fname)

assert len(scpi) > 0

cache_file = fname + ".cache.json"

run_scpi_file(cache_file, instrument)
```

---

# Visualization and Debugging

The project includes waveform visualization utilities using Matplotlib to verify waveform correctness before uploading signals to hardware.

Visualization enables:

- Time-domain debugging
- Signal verification
- Waveform arithmetic validation
- Frequency comparison
- Experiment sanity checking

Example pipeline:

```text
DSL → Waveform → Plot → SCPI
```

---

# Experiment Caching

Compiled SCPI command streams are cached as JSON files for reproducibility and replay.

Example cache format:

```json
{
  "source": "waveforms.awg",
  "commands": [
    ":SOUR1:FUNC SIN",
    ":SOUR1:FREQ 1000000.0",
    ":OUTP1 ON"
  ]
}
```

Cached experiments can later be replayed directly onto an instrument without recompilation.

---

# Project Structure

```text
project/
│
├── parserAndGen.py
├── test_bench.py
├── runFile.py
├── waveforms.awg
├── waveforms.awg.cache.json
└── README.md
```

---

# Future Work
Planned improvements include:
- converting to a functional language such as SML 
- Parentheses support
- Multi-waveform chaining
- FFT analysis tools
- Pulse scheduling
- Hardware abstraction layer
- Support for additional AWG vendors
---

# Author

**Arnav Nanda**  
Duke Quantum Center  
2026
