## Design and Implementation of CMOS Full Adder Using Synopsys EDA Tools

## AIM

To design and implement a 1-bit CMOS Full Adder using Synopsys Custom Compiler and verify its functionality through transient analysis simulation.

## TOOLS REQUIRED

**1. Synopsys EDA Suite**

- Synopsys Custom Compiler – For CMOS transistor-level schematic design.
- Synopsys PrimeWave Design Environment – For simulation setup and waveform analysis.
- Synopsys PrimeSim HSPICE – For circuit simulation and analysis.

**2. Process Design Kit (PDK)**

- CMOS technology library (e.g., 180 nm or 45 nm technology).

**3. Computer System**

- Computer with Synopsys EDA tools installed.
- Linux-based operating environment compatible with the installed tools.

## THEORY

A Full Adder is a combinational logic circuit used to perform the addition of three binary input bits. It consists of three inputs: A, B and Carry-in (Cin), and produces two outputs: Sum (S) and Carry-out (Cout).

The Sum output represents the least significant bit of the addition, while the Carry-out represents the carry generated during the addition.

A Full Adder is widely used in arithmetic circuits, processors, ALUs and digital systems.

The Full Adder can be implemented using CMOS technology with PMOS and NMOS transistors to perform the required logic operations.




### Boolean Expressions

**Sum Output:**

S = A ⊕ B ⊕ Cin

**Carry Output:**

Cout = AB + ACin + BCin

## PROCEDURE

### 1. Launch Synopsys Custom Compiler Environment

- Open Synopsys Custom Compiler.
- Create a new design library.
- Associate the library with the appropriate CMOS technology PDK.
- Create a new schematic cell view for the Full Adder design.

### 2. Schematic Design

- Select the required PMOS and NMOS transistors from the technology library.
- Place the transistors in the schematic editor.
- Connect the transistors according to the Full Adder Boolean expressions.
- Implement the Sum and Carry logic networks.
- Connect the input terminals A, B and Cin.
- Connect the power supply terminal to VDD and the ground terminal to GND.
- Connect the output terminals for Sum and Carry.
- Assign suitable transistor dimensions according to the selected technology.
- Check all electrical connections and save the schematic.

### 3. Simulation

- Check the schematic for errors.
- Create a testbench for the CMOS Full Adder.
- Connect VDC to provide the required supply voltage.
- Connect VPULSE sources to apply the input signals A, B and Cin.
- Launch Synopsys PrimeWave Design Environment.
- Select PrimeSim HSPICE as the simulator.
- Configure transient analysis.
- Set the simulation parameters, including supply voltage, pulse period, rise time, fall time and simulation stop time.
- Run the simulation.
- Observe the Sum and Carry output waveforms.
- Verify the simulated outputs with the Full Adder truth table.

## FULL ADDER TRUTH TABLE

| A | B | Cin | Sum | Cout |
| - | - | --- | --- | ---- |
| 0 | 0 | 0   | 0   | 0    |
| 0 | 0 | 1   | 1   | 0    |
| 0 | 1 | 0   | 1   | 0    |
| 0 | 1 | 1   | 0   | 1    |
| 1 | 0 | 0   | 1   | 0    |
| 1 | 0 | 1   | 0   | 1    |
| 1 | 1 | 0   | 0   | 1    |
| 1 | 1 | 1   | 1   | 1    |

## CIRCUIT DIAGRAM

**1. CMOS Full Adder Transistor-Level Schematic:**

The circuit is implemented using PMOS and NMOS transistors to realize the Sum and Carry logic functions.

The three inputs are A, B and Cin, and the two outputs are Sum and Cout.



<img width="742" height="447" alt="Screenshot 2026-12-11 190617" src="https://github.com/user-attachments/assets/d1a93f62-7eda-4f87-8e09-43875b4f4eb7" />




## OUTPUT

### 1. Transistor-Level Schematic

The CMOS Full Adder circuit is designed using Synopsys Custom Compiler.


<img width="1920" height="1080" alt="Screenshot 2026-12-12 150813" src="https://github.com/user-attachments/assets/6bec6670-1ba7-4dec-9cb1-8cdb6dba1c03" />


### 2. Transient Analysis Output

The transient analysis waveform displays the three input signals A, B and Cin, along with the corresponding Sum and Carry outputs.

The output waveforms are verified for all eight possible input combinations.
<img width="1920" height="1080" alt="Screenshot 2026-12-12 150805" src="https://github.com/user-attachments/assets/2dfd6831-6ee8-4388-ba3a-193ecf9f09c3" />

### 3. Output Waveform

### 1. Transistor-Level Schematic

The CMOS Full Adder circuit is designed using Synopsys Custom Compiler.

<img width="1920" height="1080" alt="Screenshot 2026-12-12 150753" src="https://github.com/user-attachments/assets/9148b29b-3e3b-47f6-a8cd-7b77c8e2dbb7" />


## RESULTS

1. Successfully designed the CMOS Full Adder circuit using Synopsys Custom Compiler.
2. Implemented the Sum and Carry logic using PMOS and NMOS transistors.
3. Performed transient analysis using Synopsys PrimeWave Design Environment.
4. Verified the Sum and Carry outputs for all eight input combinations.

Thus, the CMOS Full Adder was successfully designed and its functionality was verified through transient analysis.
