# CrackMe Serial Reverse Engineering

## Project Overview
Static reverse engineering of a Windows CrackMe executable to understand its serial-key validation mechanism.

## Tools Used
- PE-bear
- Ghidra

## Analysis Performed
- Inspected PE structure, sections and imported libraries.
- Located the `serial Key:` input prompt.
- Followed cross-references in Ghidra.
- Analyzed the main function `FUN_140001290`.
- Recovered the serial-generation algorithm.
- Identified an anti-debugging check using the PEB BeingDebugged flag.

## Serial Generation Algorithm

The program starts with 1337 and adds a position-weighted XOR transformation of each username character.

`Serial = 1337 + Σ ((ASCII character XOR 42) × position)`

Example:

- Username: `test`
- Calculated serial: `2212`

*This value is statically calculated and has not yet been runtime-verified.*

## Project Status
- [x] PE-bear inspection
- [x] String analysis
- [x] Ghidra decompilation
- [x] Serial algorithm recovery
- [x] Anti-debugging code identification
- [ ] Runtime verification
- [ ] x64dbg dynamic analysis

## Report
See `Crackme_Project_2_Reverse_Engineering_Report.pdf` for the detailed analysis.

## Disclaimer
Educational reverse-engineering project. Performed for learning Windows executable analysis.
