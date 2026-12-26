# Digital Door Lock Using a 7485 Comparator (No Microcontroller)

A card-style door lock built entirely from digital logic ICs. The user enters a 4-bit code on push buttons, a 7485 magnitude comparator checks it against a code stored on a DIP switch, and a ULN2803 driver energises a 5 V solenoid only when the codes match.

Digital Logic Design project, FAST-NUCES Karachi (2024).

**Demo:** [video of the working lock](Hardware_IMGS/DOOR%20LOCK%202.mp4) and photos in [`Hardware_IMGS`](Hardware_IMGS).

## My role

I designed and built this project myself from scratch: the logic design, component selection, breadboard circuit, solenoid driver stage, testing and debugging.

## How it works

1. **Input:** the user enters a 4-bit code with four push buttons
2. **Stored code:** the correct code is set on a DIP switch
3. **Compare:** a 7485 comparator checks the two codes; its A=B output goes HIGH only on a match
4. **Drive:** the ULN2803 Darlington array boosts that signal to drive a high-current load
5. **Unlock:** the 5 V solenoid energises and the lock opens; a wrong code keeps it locked

## Components

| Part | Purpose |
|---|---|
| 7485 | 4-bit magnitude comparator |
| ULN2803 | Darlington driver for the solenoid (up to 500 mA per channel) |
| DIP switch | Stores the access code |
| Push buttons (x4) | User code entry |
| 5 V solenoid | Lock mechanism |
| LED, resistors, breadboard | Status indication and wiring |
| Li-ion cells | Power supply |

Total parts cost was roughly PKR 1,600.

## Results

- The comparator correctly separated matching and non-matching codes in every test
- The A=B output reliably triggered the ULN2803
- The solenoid opened only for the correct code

## Possible upgrades

- RFID card authentication
- A microcontroller (Arduino or ESP32) for longer codes and logging
- An LCD for status messages

## Repository contents

- `Hardware_IMGS/` demo video and photos of the built circuit
- `Project_Report/` full project report

*This repository was first published from a classmate's account and later moved here.*
