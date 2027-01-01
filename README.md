# USART Design and Verification

A USART in SystemVerilog that switches between asynchronous and synchronous modes at run time, verified with a class-based layered testbench.

## Design features
- 8-bit data, LSB first, 1 start bit and 1 stop bit in async mode
- Clock output (`sclk`) in sync mode
- Start bit checked again at mid-bit to reject glitches
- Mid-bit data sampling in async mode
- Framing error detection
- Configurable bit period (`CLKS_PER_BIT`)

## Testbench
- **Generator:** creates directed, random and error frames
- **Driver:** drives the DUT through a virtual interface
- **Monitor:** captures received frames
- **Scoreboard:** compares expected and received data, and collects coverage
- **Assertions:** three concurrent SVA properties in the interface

The transmitter is looped back to the receiver. Mailboxes connect the testbench components.

## Test plan

| Test | Frames |
|---|---|
| Directed async | 3 |
| Directed sync | 4 |
| Constrained random, both modes | 20 |
| Framing error injection | 1 |

## Results

| Check | Result |
|---|---|
| Valid frames passed | 27 / 27 |
| Injected framing errors detected | 1 / 1 |
| Functional coverage | 100% |

### Waveform: async frame, data 0xA5
![Waveform](results/waveform.png)

## Future work
- Two-stage synchronizer on the serial input
- External clock input for sync mode
- Parity and configurable data width
