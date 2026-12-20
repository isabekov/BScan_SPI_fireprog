# BScan_SPI_fireprog

A core which uses the BSCAN_SPARTAN3 primitive to transfer a configuration bit-stream from JTAG to SPI.
It should be used together with [fireprog](https://github.com/isabekov/fireprog) (also Papilio-Loader) to program the SPI flash memory connected to the Spartan-3
chip. `bscan_spi.vhd` is taken from the Papilio-Loader project (Jochem Govers).

Constraints (`XC3S50AVQ100.ucf`) were adapted for the Prometheus FPGA board, which has an M25PE10 SPI flash connected
to a Spartan-3A (XC3S50A) in a VQ100 package. `bscan_spi.bit` is the compiled bit-stream for that chip.

Usage (`-r` triggers a reconfiguration of the FPGA afterwards):

    $ fireprog -v -f Circuit.bit -b bscan_spi.bit -r

## How it works

The sections below explain how [fireprog](https://github.com/isabekov/fireprog) and `bscan_spi.vhd` work together to write a configuration bitstream into the SPI
flash next to the Spartan-3A on the Prometheus board: an XC3S50A in a VQ100 package, a Micron/Numonyx M25PE10 (1 Mbit)
flash and an FT232H USB-to-JTAG adapter.

The method is what Xilinx calls *indirect in-system programming* in
[XAPP974 "Indirect Programming of SPI Serial Flash PROMs with Spartan-3A FPGAs"](https://docs.amd.com/api/khub/documents/8FbFLfJxTHsTmsMRTQxx2Q/content)
(v1.1.3, March 2009). The flash has no JTAG port, so a small design is loaded into the FPGA first. That design turns
JTAG shifts into SPI transactions on the FPGA's configuration pins. iMPACT does the same with a closed Xilinx core.
[fireprog](https://github.com/isabekov/fireprog) uses this open bridge instead.

```mermaid
flowchart LR
    PC["PC<br/>fireprog"] -- USB --> FT["FT232H<br/>MPSSE, 6 MHz TCK"]
    FT -- JTAG --> FPGA["XC3S50A<br/>bscan_spi.bit in SRAM:<br/>USER1 DR ↔ SPI bridge"]
    FPGA -- SPI --> FL["M25PE10<br/>Master SPI boot flash"]
```

### 1. Overall sequence

`fireprog -v -f Circuit.bit -b bscan_spi.bit [-r]`:

| Step | What happens | Code |
|---|---|---|
| 1 | Open the FT232H (VID:PID 0403:6014), MPSSE mode, TCK 6 MHz | [`IOFtdi::IOFtdi`](https://github.com/isabekov/fireprog/blob/ee903198e93998065e620733f6e0d0a3f94e3486/src/ioftdi.cpp#L32) |
| 2 | Scan the chain, read the IDCODE: 0x02210093 = XC3S50A, IR length 6, family 0x11 | [`get_id`](https://github.com/isabekov/fireprog/blob/ee903198e93998065e620733f6e0d0a3f94e3486/src/butterfly.cpp#L54), [`devlist.h`](https://github.com/isabekov/fireprog/blob/ee903198e93998065e620733f6e0d0a3f94e3486/src/devlist.h#L2) |
| 3 | Load `bscan_spi.bit` into the FPGA's configuration SRAM over JTAG | [`ProgAlgXC3S::array_program`](https://github.com/isabekov/fireprog/blob/ee903198e93998065e620733f6e0d0a3f94e3486/src/progalgxc3s.cpp#L134) |
| 4 | Select USER1 (IR = 0x02). From now on every DR scan is one SPI transaction | [`ProgAlgSpi::ProgramSpi`](https://github.com/isabekov/fireprog/blob/ee903198e93998065e620733f6e0d0a3f94e3486/src/progalgspi.cpp#L1028) |
| 5 | Identify the flash (JEDEC ID), erase the sectors the file needs, blank-check | [`Spi_Identify`](https://github.com/isabekov/fireprog/blob/ee903198e93998065e620733f6e0d0a3f94e3486/src/progalgspi.cpp#L151), [`Spi_PartialErase`](https://github.com/isabekov/fireprog/blob/ee903198e93998065e620733f6e0d0a3f94e3486/src/progalgspi.cpp#L585), [`Spi_Verify`](https://github.com/isabekov/fireprog/blob/ee903198e93998065e620733f6e0d0a3f94e3486/src/progalgspi.cpp#L925) |
| 6 | Program page by page (256 bytes), then read back and compare | [`Spi_Write`](https://github.com/isabekov/fireprog/blob/ee903198e93998065e620733f6e0d0a3f94e3486/src/progalgspi.cpp#L744), [`Spi_Verify`](https://github.com/isabekov/fireprog/blob/ee903198e93998065e620733f6e0d0a3f94e3486/src/progalgspi.cpp#L925) |
| 7 | JPROGRAM (IR = 0x0B): the FPGA clears its SRAM and boots again, now from the flash (if its mode pins select Master SPI, see section 6) | end of [`ProgramSpi`](https://github.com/isabekov/fireprog/blob/ee903198e93998065e620733f6e0d0a3f94e3486/src/progalgspi.cpp#L1028) |
| 8 | With `-r`: also send a REBOOT/IPROG command packet through CFG_IN | [`ProgAlgXC3S::Reconfigure`](https://github.com/isabekov/fireprog/blob/ee903198e93998065e620733f6e0d0a3f94e3486/src/progalgxc3s.cpp#L164) |

Other modes: `-s e` (erase only: bulk erase and blank check, no `-f` needed), `-s p` (program only), `-s v` (verify
only), `-a/-A addr:file` (append a binary file after the bitstream, plain or bit reversed).

### 2. Hardware and pins

#### FPGA pins used by bscan_spi (`XC3S50AVQ100.ucf`)

These are the Spartan-3A's own SPI configuration pins (bank 2). The bridge therefore drives the same wires the FPGA
itself uses to read the flash at boot. The pin functions come from ISE's package file (`partgen -v xc3s50avq100`).

| bscan_spi port | VQ100 pin | Pin name (package file) | Flash pin (XAPP974 Table 1) | Role while bridging |
|---|---|---|---|---|
| `SPI_MOSI` | P46 | IO_2/**MOSI**/CSI_B | D (data in) | FPGA → flash data = JTAG TDI |
| `SPI_MISO` | P51 | IO_L11N_2/D0/**DIN**/MISO | Q (data out) | flash → FPGA data, returned on TDO |
| `SPI_CS`   | P27 | IO_L02N_2/**CSO_B** | S (chip select, active low) | low during one transaction |
| `SPI_SCK`  | P53 | IO_L12N_2/**CCLK** | C (clock) | = DRCK1 (JTAG TCK) while shifting |

Other configuration pins of the XC3S50A-VQ100:

| Function | Pin(s) | Notes (XAPP974 Table 2) |
|---|---|---|
| M2, M1, M0 (mode) | P24, P23, P25 | 001 = Master SPI (boot from flash), 101 = JTAG. Sampled when INIT_B goes high |
| VS2, VS1, VS0 (SPI variant) | P29, P30, P31 | read command the FPGA uses at boot. 101 = READ 0x03 (Figure 2) |
| INIT_B | P48 | open drain, needs a 4.7 kΩ pull-up |
| DONE | P54 | high when configured |
| PROG_B | P100 | low pulse restarts configuration |
| PUDC_B | P99 | low = pull-ups on all I/Os during configuration |
| TMS, TDI, TCK, TDO | P1, P2, P76, P75 | the JTAG port |

The flash's W (write protect) and HOLD pins must be high while erasing or programming (XAPP974 Table 1).

#### FT232H (MPSSE) pins as [fireprog](https://github.com/isabekov/fireprog) sets them

| FT232H pin | JTAG signal | Direction | Initial level |
|---|---|---|---|
| ADBUS0 | TCK | out | 0 |
| ADBUS1 | TDI | out | 0 |
| ADBUS2 | TDO | in | — |
| ADBUS3 | TMS | out | 1 |
| ACBUS2 | — | out | 1 |

Settings: [`SET_BITS_LOW 0x08 0x0b`](https://github.com/isabekov/fireprog/blob/ee903198e93998065e620733f6e0d0a3f94e3486/src/ioftdi.cpp#L111), [`SET_BITS_HIGH 0x04 0x04`](https://github.com/isabekov/fireprog/blob/ee903198e93998065e620733f6e0d0a3f94e3486/src/ioftdi.cpp#L113), [`TCK_DIVISOR 0`](https://github.com/isabekov/fireprog/blob/ee903198e93998065e620733f6e0d0a3f94e3486/src/ioftdi.cpp#L112). [fireprog](https://github.com/isabekov/fireprog) never disables the FT232H's
divide-by-5 prescaler, so TCK = 12 MHz / 2 = 6 MHz. Data is shifted LSB first, TDI changes on TCK's falling edge.
OpenOCD's `FT232H.cfg` (`ftdi_layout_init 0x0088 0x008b`) uses the same four JTAG pins and also drives ADBUS7 high.

### 3. Step 3: loading bscan_spi.bit into the FPGA

[`ProgAlgXC3S::array_program`](https://github.com/isabekov/fireprog/blob/ee903198e93998065e620733f6e0d0a3f94e3486/src/progalgxc3s.cpp#L134), with the Spartan-3A's 6-bit JTAG instructions:

| Instruction | IR code | Use |
|---|---|---|
| ISC_ENABLE | 0x10 | enter in-system configuration (5-bit DR of zeros, 16 TCK) |
| JPROGRAM | 0x0B | clear the configuration memory, as PROG_B does |
| CFG_IN | 0x05 | IR captured repeatedly until bit 4 ("house cleaning done") is set |
| JSHUTDOWN | 0x0D | shut down, 16 TCK |
| CFG_IN | 0x05 | shift the whole bitstream into the configuration logic |
| JSTART | 0x0C | startup sequence, 32 TCK |
| BYPASS | 0x3F | |
| ISC_DISABLE | 0x16 | leave ISC, 16 TCK |
| BYPASS | 0x3F | IR capture polled (up to 50 ms) until `& 0x23 == 0x21`, i.e. DONE (bit 5) = 1 |

The IR capture value tells the state: bit 5 DONE, bit 4 house cleaning done, bit 3 ISC enabled, bit 2 ISC done,
bits 1:0 = 01. `fireprog -c` prints these bits; `fireprog -C` reads the STAT register (DONE, INIT, MODE pins, …).

The `.bit` file's header is skipped. For the FPGA path each byte is bit reversed ([`readFile(name)`](https://github.com/isabekov/fireprog/blob/ee903198e93998065e620733f6e0d0a3f94e3486/src/bitfile.cpp#L57), flip = true),
because JTAG shifts LSB first and configuration data is MSB first.

### 4. Step 4: the bridge, bscan_spi.vhd

#### The BSCAN primitive

`BSCAN_SPARTAN3` (ISE maps it to the Spartan-3A's `BSCAN_SPARTAN3A`) exposes the TAP to the user design. The bridge
uses only USER1:

| Signal | Meaning |
|---|---|
| `SEL1` | 1 while USER1 is the current instruction |
| `DRCK1` | TCK, gated: toggles in Capture-DR and Shift-DR while USER1 is selected |
| `SHIFT`, `CAPTURE`, `UPDATE`, `RESET` | TAP is in Shift-DR / Capture-DR / Update-DR / Test-Logic-Reset |
| `TDI` | JTAG TDI |
| `TDO1` | what the TAP sends out on TDO in USER1's Shift-DR |

#### Pin drive (combinational process)

| Condition | SPI_SCK | SPI_MOSI | SPI_CS |
|---|---|---|---|
| USER1 not selected | Z | Z | Z |
| USER1, not shifting | 1 | 0 | `not (CS_GO and not CS_STOP)` |
| USER1, Shift-DR | **DRCK1** | **TDI** | `not (CS_GO and not CS_STOP)` |

So MOSI is TDI itself and SCK is TCK itself. Each bit shifted through the DR is clocked into the flash, but chip
select is only low for the bits of the command.

#### State (two DRCK1 processes)

* `reset = CAPTURE or RESET or UPDATE or not SEL1` clears everything asynchronously. Every DR scan therefore starts
  fresh, and CS goes high at Update-DR at the latest: **one DR scan = one SPI transaction**.
* Rising edge of DRCK1: `tdi_mem` (32 bits) shifts TDI in; `tdo_mem` (8 bits) shifts MISO in; `CS_STOP` is set once
  `CS_GO = 1` and `len = 0`.
* Falling edge of DRCK1: until a header has been seen, look for `tdi_mem(31:16) = 0x59A6` (`0101100110100110`). When
  found, load `len = tdi_mem(15:0)` and set `CS_GO` (if len > 0). After that, `len` counts down by one per falling
  edge.
* `TDO1 = tdo_mem(7)`: MISO comes back on TDO delayed by 8 bits.

#### Bits of one DR scan

[`Spi_Command(tdi, tdo, L)`](https://github.com/isabekov/fireprog/blob/ee903198e93998065e620733f6e0d0a3f94e3486/src/progalgspi.cpp#L67) builds a DR of `8 × (bytes + 5)` bits, where bytes = ⌈L/8⌉:

```mermaid
flowchart LR
    subgraph H["Header, 32 bits: CS high, bridge waits for it"]
        direction LR
        B0["0x59"] --> B1["0xA6"] --> B2["L[15:8]"] --> B3["L[7:0]"]
    end
    subgraph D["SPI bytes: CS low for L+1 SCK edges"]
        D0["command, address, data<br/>(MSB of each byte first)"]
    end
    subgraph P["Pad: CS high"]
        P0["1 byte"]
    end
    B3 --> D0 --> P0
```

DR bits are shifted left to right (first to last). On TDO, reply byte k comes back as DR byte k+5
(4 header bytes + 8-bit delay).

* Every byte is bit reversed ([`bRevTable`](https://github.com/isabekov/fireprog/blob/ee903198e93998065e620733f6e0d0a3f94e3486/src/tools.cpp#L5)) before shifting. JTAG sends LSB first, so the flash sees each byte MSB
  first, and the header lands in `tdi_mem` as 0x59A6_LLLL.
* After the falling edge that ends the 32-bit header, CS goes low. SCK is low at that moment, so the flash runs in
  SPI mode 0: it samples MOSI on SCK's rising edge, while TDI changes on TCK's falling edge.
* `CS_STOP` is registered on the rising edge where `len` has reached 0. That edge itself still sees CS low, so the
  flash receives **L + 1** clock edges. [fireprog](https://github.com/isabekov/fireprog) therefore passes L = (number of bits − 1) for commands that must end
  on a byte boundary: 7 for WREN, 31 for Sector Erase, `8 × 260 − 1` for Page Program. For reads it passes the full
  length; the extra clock is harmless there.
* The trailing pad byte gives the 8-bit-delayed MISO data time to come out on TDO. Its SCK edges happen with CS high,
  so the flash ignores them.
* At Update-DR the reset clears the state and CS goes high. Between scans SCK idles high and MOSI low.

#### Why the 0x59A6 header (`0101100110100110`)

The 16-bit value 0x59A6 is a start marker. Until the bridge has seen it, followed by the 16-bit length, CS stays high and
the flash ignores whatever is on MOSI.

* **Finding the start of the command.** While USER1 is selected, every TCK in Shift-DR also clocks SCK, and the bridge
  cannot tell which bit is the first real one. Other devices in the JTAG chain that sit in BYPASS add one bit each in
  front of the data, and there may be an extra DRCK1 edge around Capture-DR. On every falling edge of DRCK1 the bridge
  compares the last 32 bits received (`tdi_mem(31:16) = 0x59A6`), so any number of junk bits before the header are
  skipped. Once it matches, `tdi_mem(15:0)` becomes `len`, CS goes low and the following bits go to the flash.
* **Protecting the flash from stray scans.** A tool that selects USER1 and shifts arbitrary data (chain detection, a
  mistake) almost never produces a match, so CS never goes low and the flash cannot receive an accidental erase or
  write command. The pattern mixes 0s and 1s, unlike the all-0 or all-1 streams that stuck lines or idle scans
  produce, and 0xA6 is the bitwise inverse of 0x59 (`01011001` / `10100110`), so it is unlikely to occur by chance.
* **Telling the bridge when to stop.** SCK keeps toggling for the whole DR scan, including the trailing pad byte that
  brings the last MISO bits out on TDO. The length after the marker tells the bridge when to raise CS again, so those
  extra clocks never reach the flash.

The value itself means nothing to the flash or the FPGA. It is a convention shared by `bscan_spi.vhd` and fireprog
([`Spi_Command`](https://github.com/isabekov/fireprog/blob/ee903198e93998065e620733f6e0d0a3f94e3486/src/progalgspi.cpp#L67) in [`progalgspi.cpp`](https://github.com/isabekov/fireprog/blob/ee903198e93998065e620733f6e0d0a3f94e3486/src/progalgspi.cpp) sends the bytes 0x59 and 0xA6), carried over from xc3sprog's JTAG-to-SPI bridge.
Any other value works as long as both sides change it together.

### 5. Steps 5–6: SPI commands for the M25PE10

The M25PE10 is recognised by its JEDEC ID 20 80 11: 512 pages × 256 bytes = 128 KiB, 64 KiB sectors, `FlashType =
GENERIC`, 24-bit addresses.

| Operation | SPI bytes (MSB first) | L passed | Notes |
|---|---|---|---|
| Read ID | `9F` + 4 dummy | 40 | reply bytes 1..3 = manufacturer, type, capacity |
| Read status | `05` + 1 dummy | 16 | bit 0 WIP (busy), bit 1 WEL (write enabled) |
| Write enable | `06` | 7 | then status polled until `& 0x1F == 0x02` (WEL = 1, not busy) |
| Sector erase | `D8 A23..A0` | 31 | one per 64 KiB sector the file touches; WIP polled every 1 s |
| Bulk erase (`-s e` only) | `C7` | 7 | WIP polled every 1 s |
| Page program | `02 A23..A0` + 256 data bytes | 8·260 − 1 | WREN before each page, WIP polled every 4 ms |
| Read | `03 A23..A0` + N dummy | 8·(N+4) | used for the blank check (0xFF) and for verify |

Sequence for `-s a` (the default): identify → check the file fits → sector erase → blank check → program all pages →
verify all pages → JPROGRAM.

The flash gets the `.bit` file's data bytes unchanged ([`readFile(name, false)`](https://github.com/isabekov/fireprog/blob/ee903198e93998065e620733f6e0d0a3f94e3486/src/bitfile.cpp#L57), no bit flip, header removed). That is
the byte order the FPGA expects when it reads the flash MSB first in Master SPI mode. XAPP974 calls this an
"SPI-formatted" file, bit reversed relative to a Xilinx PROM file. An XC3S50A bitstream is about 54 KB, so it fits in
the first 64 KiB sector.

Leftovers from the Atmel DataFlash code path, harmless on the M25PE10:
* After each page, [`Spi_Write`](https://github.com/isabekov/fireprog/blob/ee903198e93998065e620733f6e0d0a3f94e3486/src/progalgspi.cpp#L744) also sends [`0x88`](https://github.com/isabekov/fireprog/blob/ee903198e93998065e620733f6e0d0a3f94e3486/src/progalgspi.cpp#L853) (Atmel "buffer to main memory"). It isn't a valid M25PE command, so
  the flash ignores it.
* In [`ProgramSpi`](https://github.com/isabekov/fireprog/blob/ee903198e93998065e620733f6e0d0a3f94e3486/src/progalgspi.cpp#L1028), [`if (!Spi_Identify() && !Spi_Check()) return false;`](https://github.com/isabekov/fireprog/blob/ee903198e93998065e620733f6e0d0a3f94e3486/src/progalgspi.cpp#L1038) continues when only one of the two checks
  passes.

### 6. Step 7–8: booting from the flash

The FPGA reads the flash itself only when configuration restarts (power-up, PROG_B low, or JPROGRAM) **and** its mode
pins select Master SPI:

* **M[2:0] = 001** (Master SPI). With **101** (JTAG) the FPGA waits for JTAG and never reads the flash. XAPP974 Figure 2
  suggests a jumper on M2 to switch between the two.
* **VS[2:0]** selects the read command the FPGA sends. 101 = READ (0x03), as in XAPP974 Figure 2. The M25PE10 accepts
  0x03.
* The bitstream for the flash should be built with `bitgen -g StartUpClk:Cclk` (XAPP974; the BScan_LCD_Test
  Makefile does this). A JTAG download replaces it with JtagClk on the fly.
* **CCLK** is then driven by the FPGA's oscillator at the rate set by bitgen's ConfigRate (25 in the LCD project).

**Measured on this board:** iMPACT's status readback during today's programming showed **M0 = 1, M1 = 0, M2 = 1
(M[2:0] = 101, JTAG mode)** and VS[2:0] = 101 (READ 0x03). With those mode pins, the JPROGRAM at the end of
[`ProgramSpi`](https://github.com/isabekov/fireprog/blob/ee903198e93998065e620733f6e0d0a3f94e3486/src/progalgspi.cpp#L1028) (and `-r`) clears the FPGA but it will **not** load the design from the flash. Set M2 low (M[2:0] = 001)
for the flash to be used at power-up or after reconfiguration. Check the board's M2 strap or jumper. `fireprog -C`
prints the MODE pins.

`-r` ([`ProgAlgXC3S::Reconfigure`](https://github.com/isabekov/fireprog/blob/ee903198e93998065e620733f6e0d0a3f94e3486/src/progalgxc3s.cpp#L164)) sends JSHUTDOWN, then this packet through CFG_IN, then JSTART:

| Bytes as stored ([`xc3sbuf`](https://github.com/isabekov/fireprog/blob/ee903198e93998065e620733f6e0d0a3f94e3486/src/progalgxc3s.cpp#L188)) | Word as seen by the FPGA (each byte bit reversed) | Meaning |
|---|---|---|
| ff ff | FFFF | dummy |
| 55 99 | AA99 | sync word (Spartan-3A) |
| 0c 85 | 30A1 | type 1 write, 1 word, to CMD |
| 00 70 | 000E | IPROG (reboot) |
| 04 00, 04 00 | 2000, 2000 | NOOP |

The source comments name the words in the opposite order of the arrays: the comment above [`xc3sbuf`](https://github.com/isabekov/fireprog/blob/ee903198e93998065e620733f6e0d0a3f94e3486/src/progalgxc3s.cpp#L188) (AR #31913,
"9955 / 850c / 7000") and the one above [`xc6sbuf`](https://github.com/isabekov/fireprog/blob/ee903198e93998065e620733f6e0d0a3f94e3486/src/progalgxc3s.cpp#L198) (XTP038, "AA99 5566 / 30A1 / 000E") are swapped. The bytes above
are the ones actually sent to the Spartan-3A.

### 7. Practical notes

* Only one program can use the adapter: stop OpenOCD and close iMPACT before running [fireprog](https://github.com/isabekov/fireprog).
* Programming the flash replaces whatever design is running: bscan_spi.bit is loaded into the FPGA first.
* `bscan_spi.bit` in this folder is built for the XC3S50A-VQ100 with `XC3S50AVQ100.ucf`. Rebuild it if the pins or
  the device change.
* Erase-only and program/verify-only runs: `fireprog -b bscan_spi.bit -s e`, `-f Circuit.bit -b bscan_spi.bit -s p`,
  `-s v`.
* [fireprog](https://github.com/isabekov/fireprog) sources ([`src/`](https://github.com/isabekov/fireprog/tree/ee903198e93998065e620733f6e0d0a3f94e3486/src)): [`butterfly.cpp`](https://github.com/isabekov/fireprog/blob/ee903198e93998065e620733f6e0d0a3f94e3486/src/butterfly.cpp) (main), [`progalgxc3s.cpp`](https://github.com/isabekov/fireprog/blob/ee903198e93998065e620733f6e0d0a3f94e3486/src/progalgxc3s.cpp) (FPGA configuration over JTAG), [`progalgspi.cpp`](https://github.com/isabekov/fireprog/blob/ee903198e93998065e620733f6e0d0a3f94e3486/src/progalgspi.cpp) (SPI flash
  algorithms), [`jtag.cpp`](https://github.com/isabekov/fireprog/blob/ee903198e93998065e620733f6e0d0a3f94e3486/src/jtag.cpp) / [`iobase.cpp`](https://github.com/isabekov/fireprog/blob/ee903198e93998065e620733f6e0d0a3f94e3486/src/iobase.cpp) / [`ioftdi.cpp`](https://github.com/isabekov/fireprog/blob/ee903198e93998065e620733f6e0d0a3f94e3486/src/ioftdi.cpp) (TAP state machine and FT232H MPSSE), [`bitfile.cpp`](https://github.com/isabekov/fireprog/blob/ee903198e93998065e620733f6e0d0a3f94e3486/src/bitfile.cpp) (`.bit`
  parsing, bit reversal), [`devlist.h`](https://github.com/isabekov/fireprog/blob/ee903198e93998065e620733f6e0d0a3f94e3486/src/devlist.h) (IDCODE → IR length).
