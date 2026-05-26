AWG DSL Translator for SCPI-Based Arbitrary Waveform Generation
Overview
This project is a custom domain-specific language (DSL) translator designed for controlling arbitrary waveform generators (AWGs) through SCPI commands, that will control a quantum computer in the Duke Quantum Center (DQC). The system translates human-readable waveform descriptions into low-level SCPI instructions compatible with instruments such as the Keysight M8190A Arbitrary Waveform Generator and related AWG platforms.
The translator supports:
- Standard waveform generation
- Arbitrary waveform synthesis
- Signal arithmetic and waveform composition
- SCPI command generation
- Offline caching and replay of experiments
- Visualization and debugging of generated signals

The long-term goal of the project is to provide a lightweight signal programming framework to be able to control the M8190A Arbitrary Waveform Generator that controls the placement of ions in a trapped ion quantum computer.

Architecture
The compiler pipeline follows four major stages:

'''mermaid
graph TD;
DSL Input -> Parser
Parser -> Waveform Generation
Waveform Generation -> SCPI Generation
SCPI Generation -> AWG Instrument
'''

To write a specific DSL command, the user can make a ".awg" file a program as shown below 
DSL command format: <WAVEFORM_TYPE>-<FREQUENCY>-<AMPLITUDE>-<OFFSET>[-<PHASE>]

For Arbitrary Waveoforms, a ARB flag must be added to the front to specify the specific wave type
For arbitrary waveforms, the command format is: <ARB_WAVEFORM_TYPE>-<FREQUENCY>-<AMPLITUDE>-<OFFSET>[-<PHASE>]

To add/mult/div/subtract two arbitrary waveforms we use the format <WAVEFORM1> <OPERATION> <WAVEFORM2>
DSL changes to add +, -, *, / operations for arbitrary waveforms:
An example of this is:
ARB-SINE-1kHz-1V-0V#+#ARB-TRI-500Hz-0.5V-0V

To run any file run the two commands compileFile() & run_scpi_file() in this order (An example file "runFile.py" is provided)

'''
scpi = compileFile(fname)
assert len(scpi) > 0
cache_file = fname + ".cache.json"
run_scpi_file(cache_file)
'''

