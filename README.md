# Chess Clock Built from Logic ICs (No Microcontroller)



A two-player chess clock that shows **MM:SS** and counts down independently for each player, built entirely from **CMOS 4000-series / 74HC logic ICs** — no microcontroller and no firmware. The time base is a **quartz crystal**, so timekeeping accuracy is in the range of tens of ppm.

<img width="2048" height="921" alt="image" src="https://github.com/user-attachments/assets/b85473fc-5395-47cf-9c99-9d93aabebacb" />


_The finished clock: the PCB sits in a 3D-printed enclosure, with four 7-segment displays per player showing MM:SS._

🎬 [Watch the demo video](Demo%20video.mp4)

---

## 1. Features

- Turn switching: each press of a player's button passes the turn to the opponent.
- **MM:SS** display for each side (four 7-segment LEDs per side, eight in total).
- Adjustable start time (the **minutes** part) with DIP switches, set separately for each side.
- Countdown: seconds run **from 00 back to 59**, then the minutes count down.
- **Automatic stop** at **00:00** (no wrap-around to 99:59).
- **PAUSE / RUN** SPDT 3-pin slide switch to freeze or start the clock.
- **RESET** button to reload the initial time.
- 1 Hz clock derived from a 32.768 kHz crystal and a frequency divider, replacing the NE555 circuit for much lower timing error.

---

## 2. How It Works

### 2.1. Block diagram

```
 32.768 kHz crystal
        │
   74HC4060 (oscillator + divider)  ──►  2 Hz
        │
   CD4013 (divide by 2)  ──►  shared 1 Hz clock
        │
        ├────────────────────────────────────────────┐
        ▼                                            ▼
  Side A: 4510 ─► 4511 ─► 7-seg LEDs (MM:SS)   Side B: 4510 ─► 4511 ─► 7-seg LEDs (MM:SS)
        ▲                                            ▲
        └──── Control logic (CD4011 + CD4013 + CD40106) ────┘
              • turn switching A/B    • PAUSE/RUN
              • reload 59 on seconds  • stop at 00:00 • RESET
```

### 2.2. Counters and display

Each digit uses **one CD4510 – CD4511 pair**:

- **CD4510** is a BCD up/down counter; here it is configured to **count down**.
- **CD4511** decodes BCD to 7-segment drive signals for one LED display.

Each side has four digits (tens of minutes, units of minutes, tens of seconds, units of seconds), i.e. four 4510 – 4511 pairs. All eight counters share the same 1 Hz clock, so they count **synchronously**. The carry-out (CO) of a lower stage is wired to the carry-in (CI) of the next higher stage, so a higher digit only decrements when the digit below it rolls over from 0 to 9.

### 2.3. Feedback and control logic

- **Reload to 59:** when the tens-of-seconds digit counts down from 0 it jumps to 9. A **CD4011** NAND gate detects this state and reloads the value 5, so the seconds go from 00 to 59.
- **Automatic stop at 00:00:** the carry-out of the tens-of-minutes stage is combined with a NAND gate and a **CD4013** flip-flop that latches a "time is up" flag. This flag blocks the carry-in of the units-of-seconds digit, so the counter stays at 00:00.
- **Turn switching:** a **CD4013** flip-flop is set and reset by the two player buttons (with RC filtering for debounce). Its outputs allow exactly one side to count at a time.
- **PAUSE / RUN:** the SPDT switch signal is ANDed with the turn signal using **CD4011** gates. In the PAUSE position both sides are inhibited.
- **CD40106** (Schmitt trigger) is used to invert and clean up the clock signal feeding the flag latches.

---

## 3. Main Components

| Function | Components |
|---|---|
| Oscillator and divider | 32.768 kHz crystal (two 18 pF capacitors, 1 MΩ resistor), 74HC4060, CD4013 |
| Down counting | 8 × CD4510 |
| 7-segment decoding | 8 × CD4511 |
| Display | 8 × common-cathode 7-segment LEDs, 470 Ω current-limiting resistor per segment |
| Feedback, control, turn switching | CD4011, CD4013, CD40106 |
| Time setting | 4-bit DIP switches (one per minutes digit) |
| Controls | PAUSE/RUN SPDT slide switch, two turn buttons (A/B), RESET button |
| Power | SS14 diode, AMS1117-5.0 regulator, power connector J1 |

The full list is in [`BOM.csv`](BOM.csv).

---

## 4. Specifications

| Parameter | Value |
|---|---|
| Logic supply | 5 V (via AMS1117-5.0) |
| Power source | 2 × 18650 cells in series (about 7.4 V) at J1 |
| Current consumption | about 0.2 A (measured) |
| Clock frequency | 1 Hz, from a 32.768 kHz crystal |
| Display format | MM:SS per side |
| PCB | 2 layers, designed in KiCad 10 |

**Power note:** the SS14 and the AMS1117 together drop roughly 1.5 V, so the voltage at J1 should be **about 7 V or higher** for a stable 5 V rail. Feeding exactly 5 V into J1 gives only about 3.5 V at the output.

### PCB

| Top layer | Bottom layer |
|---|---|
| ![PCB top layer](Images/Top-layer.png) | ![PCB bottom layer](Images/Back-layer.png) |

---

## 5. How to Use

1. **Power on:** switch on the battery pack so the device is powered.
2. **Pause to set values:** slide the 3-pin SPDT switch to **PAUSE**.
3. **Set the time:** use the DIP switches to set the number of minutes (MM) as a binary value for the desired time, on **both sides**.
4. **Load the time:** press the **RESET** button at the top-right corner of the board to reload the time.
5. **Start:** slide the SPDT switch to **RUN** to start the clock.
6. **Pass the turn:** after making a move, each player presses the button on their own side (outermost left/right of the board). That player's clock stops and the opponent's clock starts.

**Notes:**

- The circuit has no automatic reset at power-up, so the initial turn is undefined. If the wrong side starts running, press a player button to set the correct turn.
- When a side reaches **00:00** it stops automatically. To start a new game, slide to PAUSE, set the time again, and press RESET.

---

## 6. Repository Structure

```
.
├── BOM.csv                                   # Bill of materials
├── Demo video.mp4                            # Demo video
├── Gerbers/
│   └── Package_files_final.zip               # Gerber files for PCB fabrication
├── Images/
│   ├── Product-photo.jpg                     # Photo of the finished clock
│   ├── Top-layer.png                         # PCB top layer image
│   └── Back-layer.png                        # PCB bottom layer image
├── Reports/
│   └── Clock.rpt                             # KiCad footprint report
├── Schematic and layout/
│   ├── Clock_schematic.pdf                   # Schematic
│   └── Clock.pdf                             # PCB layout
├── Simulations/
│   └── Crystal Oscillator 32.768kHz/         # Crystal oscillator simulation
│       ├── Simulation-Comtamnamky.pdsprj     #   (Proteus)
│       └── rtc_osc_32k768.cir                #   (SPICE netlist)
├── LICENSE
├── README.md                                 # English
└── README.vi.md                              # Vietnamese
```

- Schematic: [`Clock_schematic.pdf`](Schematic%20and%20layout/Clock_schematic.pdf); layout: [`Clock.pdf`](Schematic%20and%20layout/Clock.pdf).
- Bill of materials: [`BOM.csv`](BOM.csv).
- Tools: PCB designed in **KiCad 10**; oscillator circuit simulated in **Proteus**.

---

## 7. Author and License

- Author: Quang Vũ — [github.com/DEv-vUltra](https://github.com/DEv-vUltra)
- Co-Author: Đan Huy - [github.com/DanHuyhcmus-embedded](https://github.com/DanHuyhcmus-embedded).
- License: [BSD 2-Clause](LICENSE)
