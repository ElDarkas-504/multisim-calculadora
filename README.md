# Multisim Calculator (`Calculadora Grupo 5.ms14`)

A **Multisim 14.0** digital logic/calculator circuit featuring a keypad, a **4x8 ASCII memory**, and a **5x7 LED matrix display**.

## File Included
- `Calculadora Grupo 5.ms14` — Main schematic with hierarchical blocks:
  - **Keypad (`T_1`–`T_10`, `+`, `-`, `G`, `L/J`, `=`)**
  - **`HB3` (`from-teclado-to-binario`)** — Encodes keypad inputs into 8-bit ASCII values
  - **`HB4` (`memoria-saver`)** — 4x8 memory block with save (`GUARDAR_TOK`) and sequential display (`SHOW`) control
  - **`HB1` (`binario-to-display`)** — Decodes 8-bit values to drive the 5x7 LED matrix (`d1`–`d35`)

## Intended Logic
1. Press a key (e.g., `1`) to select the character/number.
2. Press `G` (Save) to store its ASCII code in memory and advance to the next memory slot.
3. Repeat for subsequent characters (e.g., `0`).
4. Press `L` (Load/Show) to sequentially display stored characters on the 5x7 matrix.

## Current Status
Work in progress — inputs from the keypad are not yet showing properly on the 5x7 display during simulation.
