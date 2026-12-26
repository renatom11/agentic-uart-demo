# agentic-uart-demo: branch guide
Written 2026-12-26 against `main` at `b7d582c` (2026-08-25). 1 branch read. Branches move; check the sha.

This file lives on its own branch, `docs/branch-guide`. No other branch was changed to write it, and nothing in the repository was run.

## In short
A small serial port (UART) for a 50 MHz FPGA board, 115,200 baud, written in SystemVerilog. The UART is deliberately simple. The point of the repo is to show, from start to finish, the way of working developed in `agentic-fpga`: specification first, tests written by an agent that could not see the design, and every commit paired with a journal entry.

There is only one branch, `main`, with 24 commits from 12 to 25 August 2026. Nothing is waiting to be merged. The design and its test suite are done. The final gate is unsigned, because a fault campaign showed that some of the tests are weaker than they look.

**How it relates to the sister repos:** this is a project made from the template `generic-agentic-fpga-org`. Its board records the starting point as template commit `295f268`. It has its own git history, not the template's. The method comes from `agentic-fpga`.

## The main branch

### What it does
`uart_lite` sends and receives bytes as 8 data bits, no parity, one stop bit.

| File in `rtl/` | Role |
|---|---|
| `uart_pkg.sv` | The timing constants |
| `uart_tick_gen.sv` | Divides the clock into ticks |
| `uart_tx.sv` | Transmitter, 434 clock cycles per bit |
| `uart_rx.sv` | Receiver, 16 samples per bit |
| `uart_fifo.sv` | Buffer for 16 received bytes |
| `uart_lite.sv` | Top level, joins the parts and keeps the overrun flag |

The design is about 250 lines. The speed and frame format are fixed.

### Where the rest is
| Path | What it holds |
|---|---|
| `docs/specs/SPEC-uart_lite.md`, `docs/specs/requirements.md` | The specification and its 17 numbered requirements |
| `test/` | Five test benches and `run.sh`. `test/wave/` makes the waveforms for the site |
| `docs/reports/dv/WO-0002-adjudication.md` | The full result of the fault campaign |
| `docs/reports/audit/WO-0002-mutations/` | The 19 patches used in it |
| `tools/campaign_run.sh` | Applies those patches one at a time in a scratch copy and records what fails |
| `agents/`, `scripts/` | Role charters, rules, journals, commit checks, all from the template |
| `site/build.py` | Builds the website from the repo and a live test run |
| `tasks/BOARD.md` | Current state. The best place to start |

### Run and test
Not run for this guide. Needs Icarus Verilog; the board names version 12.0.

```sh
iverilog -g2012 -Wall -o /tmp/elab.out -f rtl/uart_lite.f   # does it build
bash test/run.sh                                            # the test suite
bash tools/campaign_run.sh                                  # the fault campaign
bash scripts/test_protocol.sh                               # commit rule self-test
python3 site/build.py --run                                 # the site, into site/public
```

Three CI workflows run on a push: the test suite, the journal check, and, on `main`, a build that publishes the site to GitHub Pages.

### State
- The board records 609 checks, all passing.
- The tests found a real bug before that: the first tick came one cycle early, so the start bit was 433 cycles long instead of 434. It was fixed at `27104a8`.
- Work order WO-0002 then planted 17 faults, plus two harmless edits as controls, to see what the tests would notice. Nine faults failed exactly the checks predicted, and four more were caught less completely than predicted. Four left every check green.
- The module-ready gate is not signed, and the board says why.

The four faults no check noticed:

| Fault | What is missing |
|---|---|
| `RX-3`: a false start bit is not rejected (REQ-008) | The test never sends a real false start |
| `TX-4`: the transmitter never reports that it is busy | Nothing looks at `tx_busy` while a byte is being sent |
| `LT-2`: a byte with a bad stop bit is stored | The only bad byte arrives when the buffer is already full |
| `RX-4`: one input synchroniser stage instead of two (REQ-013) | Mostly cannot be seen in simulation. The requirement calls for inspection |

The last three were predicted in advance to go unnoticed. `RX-3` was not.

### What is left
Section 11 of the adjudication lists eight repairs, none done yet. The first is a real false-start test. The board adds that the design has never been through synthesis, so its size and speed on a real FPGA are unknown.

## Worth a look
- **The README does not describe this project.** It is still the template's, word for word: it calls the repo "a cloned shell, not a finished project" and the project table is blank. The UART is described on `tasks/BOARD.md` and on the site.
- The board still lists WO-0001 as an open work order, although its milestone table marks the same work as done.
