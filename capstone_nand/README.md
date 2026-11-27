# Capstone Project: Make the Computer Draw a Box
**Nand to Tetris – I (ETCCNT301)**  
School of Engineering & Technology, K.R. Mangalam University  

**Student Name:** Satyam Kumar Jha  
**Roll Number:** B137<br>
**Personal Number K:** 37  

---

## Project Structure
- `Part_A/`: Hack CPU, Memory, and Computer HDL implementations, hardware tests, comparison files, and test programs.
- `Part_B/`: Python assembler, Hack assembly examples, generated machine code, and symbol table.
- `Part_C/`: Interactive Box program, emulator, simulation test, screenshots, report, and viva preparation.

---

## How to Run the Assembler
From the repository root, assemble the Box program:
```bash
python Part_B/assembler.py Part_C/Box.asm Part_C/Box.hack
```

To assemble programs used by the Part A computer tests:
```bash
python Part_B/assembler.py Part_B/Add.asm Part_A/Add.hack
python Part_B/assembler.py Part_B/Max.asm Part_A/Max.hack
python Part_B/assembler.py Part_B/Rect.asm Part_A/Rect.hack
```

For Pong, write the generated machine code in Part B:
```bash
python Part_B/assembler.py Part_B/Pong.asm Part_B/Pong.hack
```

## How to Run the Box Simulation
Run the test from the `Part_C` directory:
```bash
python run_test.py
```

---

## How to Run in CPU Emulator
1. Open the Nand to Tetris `CPUEmulator.bat`.
2. Load `Part_C/Box.hack`.
3. Set Animation to `Program & Data` or `No display` (Fast).
4. Click `Run`.
5. Focus the emulator and hold down any keyboard key -> solid black box appears at Row 37.
6. Release the key -> the box clears immediately back to white.
