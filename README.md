# VHDL Traffic Light Controller

![VHDL](https://img.shields.io/badge/VHDL-93-6b4fbb)
![Quartus](https://img.shields.io/badge/Intel-Quartus%20Prime-0071C5?logo=intel&logoColor=white)
![ModelSim](https://img.shields.io/badge/Sim-ModelSim-555)

Two-way traffic light controller described in VHDL with a **finite state machine**, a **seconds counter** and a **clock divider**, organized as a hierarchical design with a top-level entity. Synthesized in Intel Quartus Prime and verified in ModelSim.

Final project of the **Digital Electronics II** course of the Telecommunications Engineering program at IFSC São José, developed by **Bernardo Muniz, Ygor Martins and Germano Coelho**.

## How it works

The controller has two modes, selected by the `ATIVAR_SW` switch:

- **Flashing yellow** (`ATIVAR_SW = 0`): the yellow lights of the two roads alternate.
- **Normal cycle** (`ATIVAR_SW = 1`): road 1 green for 60 s, yellow for 5 s, then road 2 green for 30 s, yellow for 5 s, and back to road 1.

Turning the switch off during a green phase sends the controller back to flashing yellow.

```mermaid
stateDiagram-v2
    [*] --> AM1 : reset
    AM1 --> AM2 : timer = tAM
    AM2 --> AM1 : timer = tAM
    AM1 --> VD1VM2 : ativar = 1
    VD1VM2 --> AM1VM2 : timer = tVD1
    VD1VM2 --> AM1 : ativar = 0
    AM1VM2 --> VM1VD2 : timer = tAM
    VM1VD2 --> VM1AM2 : timer = tVD2
    VM1VD2 --> AM1 : ativar = 0
    VM1AM2 --> VD1VM2 : timer = tAM
```

State names follow the Portuguese colors: **VD** = green (*verde*), **AM** = yellow (*amarelo*), **VM** = red (*vermelho*). The number is the road, so `VD1VM2` means road 1 green and road 2 red. Every transition also resets the seconds counter (Mealy output `zerar_cnt`).

Top-level simulation of the normal cycle in ModelSim:

![Top-level simulation of the green cycle](docs/top_level/SIMUclicoverde.png)

## Architecture

| File | Entity | Role |
|---|---|---|
| [`controlador_semaforo.vhd`](src/controlador_semaforo.vhd) | `controlador_semaforo` | Top level: connects the three blocks below to the board's clock, switches and LEDs |
| [`FSM_semaforo.vhd`](src/FSM_semaforo.vhd) | `FSM_semaforo` | State machine that drives the six lights and resets the timer on each transition |
| [`timer_sec.vhd`](src/timer_sec.vhd) | `timer_sec` | Seconds counter, enabled once per second, with synchronous reset |
| [`div_clk.vhd`](src/div_clk.vhd) | `div_clk` | Clock divider that generates the 1 Hz enable pulse (`ena_out`) |

Timings and widths are generics of the top level:

| Generic | Default | Meaning |
|---|:---:|---|
| `tAMG` | 5 | Yellow time (s) |
| `tVD1G` | 60 | Road 1 green time (s) |
| `tVD2G` | 30 | Road 2 green time (s) |
| `Nbits_timer` | 6 | Width of the seconds counter |
| `FCLK` | 50 | Input clock frequency, in clock cycles per second |
| `Nbits_clk` | 6 | Width of the clock divider counter |

The defaults use `FCLK = 50` so simulations run quickly. To run on a board with a 50 MHz clock, set `FCLK = 50_000_000` and `Nbits_clk = 26`.

## Synthesis results

| Block | Logic elements | Registers | Pins |
|---|:---:|:---:|:---:|
| Top level | 51 | 18 | 11 |
| Clock divider | 13 | 6 | 4 |
| Seconds counter | 9 | 6 | 11 |
| FSM | 25 | 6 | 16 |

## Repository structure

```
src/             VHDL sources
sim/modelsim/    ModelSim scripts (force-based stimulus) for each block
quartus/         archived Quartus Prime project (.qar)
docs/            full report (Portuguese), its Typst source and figures
```

## How to simulate

Open ModelSim, change to the `sim/modelsim` folder and run the script for the block you want to see:

```tcl
cd sim/modelsim
do tb_controlador_semaforico.do   ;# top level
do tb_fsm_semaforo.do             ;# state machine
do tb_timer.do                    ;# seconds counter
do tb_div_clk.do                  ;# clock divider
```

To synthesize, open `quartus/controlador_semaforo.qar` in Quartus Prime (**Project > Restore Archived Project**).

## License

[MIT](LICENSE)
