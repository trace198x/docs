# Trace198x: cycle trace format and diff rules
 
**Status:** draft 0.5, 10 December 2026. Name provisional.
 
**Changes from 0.4:** three gaps found by drafting the first real descriptor (`c64-control-ports-descriptor.md`). Pins now declare low and high drive strength separately (9.3). New pin types `switch` and `power-in` (9.3). Descriptor pins may list several `also:` destinations and a `via:` path (12). Resolution rules are spelled out (9.2).
 
**Earlier:** 0.4 turned hazards into findings, kept raw capture timestamps and added the vision section. 0.3 added the retirement stream, the PlayStation stress case and connectors as nets. 0.2 designed against four core systems together and added clock domains, bus ownership, compositional descriptors, undriven policies, the input stream and the frame model.
 
## 1. Purpose
 
A common way to record what a machine did, cycle by cycle, and to find the first point where two recordings disagree. The recordings can come from any source:
 
- an Emu198x core
- an HDL simulation (GHDL, Verilator) of an FPGA core
- a transistor-level netlist simulation
- a logic analyser capture from real hardware
 
Two aims:
 
1. Turn "not cycle-exact enough" from a judgement into a failing test with a tick number attached.
2. Help people understand the hardware: what each pin does, what it is connected to, and why a machine behaves as it does when something is plugged in.
 
### Non-goals
 
- Not a save-state or snapshot format.
- Not a replacement for VCD/FST as a waveform viewer format.
- Not a way to decide which source is right. It reports divergence; a person or a third source settles it.
- Not an analogue circuit simulator. It does not compute voltages or currents.
- Not a damage predictor. It says what is connected to what and where drivers disagree. It makes no claim about whether a real machine would be harmed.
 
### Scope boundary
 
Trace198x **records and compares**. The modelling itself (nets, drive strengths, peripheral behaviour) lives in Emu198x and in the shared descriptors. This spec defines what must be recordable so that the modelling can be checked.
 
## 2. Design drivers
 
The format is shaped by four core systems at once, because each breaks a different assumption.
 
| System | What it forces |
|---|---|
| Spectrum | CPU clock stretched by contention, so ticks are master-clock counts. Floating bus returns predictable values. |
| C64 | One bus with two owners per cycle (VIC-II and CPU), bad lines, sprite DMA. Ownership must be recorded per tick, sampled on both phases. The 1541 drive is a second computer on its own clock. Control port lines are shared with the keyboard matrix. |
| NES | Two buses (CPU and PPU) on different dividers of one master clock, with several possible power-on alignments. Open bus holds its last value. Machine is console plus cartridge mapper. |
| Amiga | Asynchronous 68000 bus, DMA slots shared between copper, blitter, disk, audio and bitplanes. Configuration varies by Kickstart, chipset and RAM. Mechanical inputs (floppy). Very large traces. |
 
Further systems are used as **paper stress cases**: the format must be able to express them, but nothing is built for them in the first pass.
 
| System | What it stresses |
|---|---|
| SNES | The audio CPU runs from its own resonator, unrelated to the main master clock. There is no common tick. CPU cycle length also varies by access. |
| Atari 2600 | No fixed frame. The program generates sync, so frame and line are observed, not looked up. |
| Vectrex | No pixels. Video is analogue beam position and intensity. |
| PlayStation | Instruction cache and branch delay slots. Instructions execute with no bus activity, so pins are no longer a complete record of execution. |
 
Sanity check only: **Archimedes (ARM2)**, a pipelined RISC CPU with no cache, to confirm the retirement stream handles pipeline offset on its own.
 
A cross-cutting driver: **external connectors**. Joystick, expansion, cartridge and serial ports are where users connect things the designers did not plan for. The format must record what each pin on a connector is doing, who is driving it, and when two drivers disagree.
 
## 3. Model
 
A trace is a header, one or more clock domains, a signal table, a stream of value changes, and optionally a retirement stream, an input stream and a findings stream.
 
- **Clock domain:** a named clock with its own integer tick counter. A domain is either *derived* (a rational ratio of another domain, with a phase) or *independent* (its own nominal rate, no fixed relation to any other).
- **Tick:** an integer count within a domain. Rates are rational numbers of Hz, so nothing depends on floating point.
- **Bus:** a named group of signals (address, data, control) with an **owner** signal saying which device drives it on each tick, or `none`.
- **Net:** a single electrical node that more than one device can drive, with a resolved value and a recorded list of drivers. Connector pins are nets.
- **Value:** four-state per bit on ordinary signals (0, 1, X unknown, Z undriven). Nine-state on nets (section 9.2).
- **Change stream:** only changes are stored. A signal holds its value until its next change.
 
For a machine with one master crystal, every domain is derived from `master` and the trace has a single total order. That covers all four core systems without their peripherals.
 
### 3.1 Independent domains
 
Where two domains are independent (SNES audio CPU, C64 with a 1541, any real-hardware capture of two crystals):
 
- each domain's records carry that domain's own tick;
- the trace records **crossing events**, the points where one domain observably affects the other (a port write seen by the other side, a serial line edge);
- a diff aligns each domain separately, then compares the order and content of crossing events.
 
Exact interleaving between crossings is not compared, because it is not reproducible on real hardware either.
 
## 4. Wire formats
 
| Form | Use |
|---|---|
| VCD / FST | Import from GHDL, Verilator, sigrok. Export for waveform viewers. |
| Native binary (`.t198`) | What Emu198x writes. Compact, seekable, streamable. |
| Sidecar header (TOML or JSON) | Carries the section 5 header for imported VCD/FST, which has no place for it. |
 
The Amiga makes size an early concern, not a late one. The native binary needs chunking with an index from the start, and recording needs **windowing**: trigger on an event, keep N ticks either side, discard the rest.
 
Nine-state values map directly onto VHDL `std_logic`, so GHDL output imports without loss. Standard VCD is four-state, so nine-state nets exported to VCD are reduced, with the driver list kept in the sidecar.
 
**Captures keep their raw timestamps.** Resampling onto ticks is a derived view, and the original real-time edges are retained alongside it. They cost little and are the only record of sub-cycle timing (section 19.3).
 
## 5. Header
 
```
format:   trace198x/1
machine:  <descriptor id + hash>
parts:    [<part id + hash>, ...]
media:    [<rom / cart / disk hash>, ...]
attached: [<connector>: <device id
           + hash>, ...]
source:   emu198x | ghdl | verilator |
          netlist | capture
source_version: <tool and version>
provenance: <for captures: board
           revision, chip markings,
           rig, date, who>
clocks:
  master: {hz: <n>/<d>}
  cpu:    {from: master, div: <n>,
           phase: <n>}
  ppu:    {from: master, div: <n>,
           phase: <n>}
  drive:  {independent: true,
           hz: <n>/<d>}
buses:    [cpu, ppu, chip, ...]
connectors: [joy1, joy2, exp, ...]
level:    instruction | cycle |
          half-cycle | pixel | timing
frame:    fixed | observed
initial:  reset | power-on |
          <state hash>
sync:     <sync event, see 11>
signals:  <table, see 6>
retire:   <stream ref, see 8>
inputs:   <stream ref, see 10>
findings: <stream ref, see 9.4>
```
 
Rules:
 
- `machine`, `parts`, `media` and `attached` hashes must match between traces for a diff to proceed, unless forced.
- `phase` on a derived clock records start-up alignment. Two traces with different alignments are different scenarios, not a divergence.
- `initial: power-on` differs from `reset`: RAM contents and chip state are source-dependent and must be declared or masked.
- `frame: observed` means frame and line numbers come from sync signals in the trace, not from the descriptor.
- `attached` is the state at tick 0. Later plugging and unplugging are input events.
- `provenance` is required for captures. A capture is evidence about one physical machine, and is only as useful as the record of which one.
 
## 6. Signals
 
### 6.1 Table entry
 
```
name:     bus.cpu.data
width:    8
kind:     pin | probe | net
domain:   <clock domain>
sample:   <edge or phase>
undriven: dont-care | held | strict
```
 
- **pin:** electrically observable. Every source, including a logic analyser, can provide it.
- **probe:** internal state (registers, counters, latches). Only emulators and simulations provide it.
- **net:** a pin with more than one possible driver, carrying a nine-state resolved value and a driver list (section 9).
 
A diff runs over the signals both traces have. Probes sharpen a diagnosis; pins and nets are the baseline.
 
### 6.2 Undriven policy
 
What to do when a bus has no owner:
 
- **dont-care:** skip comparison. Default for most buses.
- **held:** the bus is expected to show a defined value (last driven value, or whatever another device happens to be putting out). Sources must report that value and it is compared. Needed for NES open bus and the Spectrum floating bus.
- **strict:** Z and X must match exactly. For simulations compared against each other.
 
### 6.3 Canonical names
 
Names are fixed per machine family, independent of source, and namespaced by bus, device or connector.
 
| Name | Meaning |
|---|---|
| `bus.<b>.addr`, `bus.<b>.data` | Address and data on bus `b` |
| `bus.<b>.owner` | Device driving bus `b` this tick, or `none` |
| `bus.<b>.rw` or `.rd_n` / `.wr_n` | Direction, as the machine defines it |
| `<dev>.irq_n`, `<dev>.nmi_n` | Interrupt lines by source device |
| `conn.<c>.pin<n>` | Net at pin `n` of connector `c` |
| `video.*` | Sync, and pixel or beam signals |
| `audio.*` | Digital audio outputs where they exist |
| `<dev>.<reg>` | Probes: internal registers and counters |
 
Starting sets per core system (pins only, to be completed):
 
| System | Buses | Notable extra pins |
|---|---|---|
| Spectrum | `cpu` | `mreq_n`, `iorq_n`, `m1_n`, `rfsh_n`, `wait_n`, `ula.cpu_clk`, `audio.ear`, `audio.mic` |
| C64 | `cpu` (shared with VIC-II) | `vic.ba`, `vic.aec`, `cpu.rdy`, `cia1.irq_n`, `cia2.nmi_n`, `pla.*` selects |
| NES | `cpu`, `ppu` | `ppu.ale`, `ppu.rd_n`, `ppu.wr_n`, `cart.irq_n`, `cpu.m2` |
| Amiga | `cpu`, `chip` | `cpu.as_n`, `cpu.uds_n`, `cpu.lds_n`, `cpu.dtack_n`, `cpu.fc`, `cpu.ipl`, `agnus.dma_slot` |
 
### 6.4 Mapping files
 
Each source ships a mapping from its own signal names to canonical ones, including polarity and bit order. Mappings live with the importer, not in the trace.
 
## 7. Levels and sampling
 
| Level | One record per | Typical source |
|---|---|---|
| instruction | retired instruction (section 8) | any emulator |
| cycle | CPU clock cycle | SingleStepTests, cycle-stepped cores |
| half-cycle | master clock edge | Emu198x, HDL sim, netlist sim |
| pixel | pixel clock | video comparison |
| timing | real-time edge | captures only (reserved, see 19.3) |
 
- A source declares its finest level. A diff runs at the finest level both share, by downsampling the finer trace.
- Each signal declares a **sample point**. Comparison happens only there. Netlist simulations glitch between edges and logic analysers have channel skew.
- On two-phase buses (C64) a signal may be sampled on both phases, giving two comparisons per cycle with different expected owners.
- Asynchronous buses (68000) are compared as **transactions** as well as by tick: address, data, strobes and the tick at which each handshake edge occurred.
- Captures are resampled onto ticks during import, with the tolerance recorded and the raw timestamps kept.
 
## 8. Retirement stream
 
A record of each instruction as it completes, kept separate from bus signals.
 
```
tick     cpu   addr      opcode    flags
104820   main  0x8000   A9 01     -
104822   main  0x8002   8D 20 D0  -
```
 
- `addr` is the address of the instruction that executed, not whatever is on the address bus.
- `flags` marks delay-slot execution, annulled instructions, interrupts taken and exceptions.
- One stream per CPU, including coprocessors and drive CPUs.
 
Why it exists:
 
- **Prefetch and pipelines** (6502, 68000, ARM): the bus address is ahead of the executing instruction.
- **Caches** (PlayStation, later ARM, 68030/68040): instructions execute with no bus activity at all.
- **Delay slots** (MIPS, SH-2): execution order differs from fetch order.
 
Emulators and simulations produce it. Captures do not, so a diff against a capture falls back to bus signals and reports that instruction-level comparison was unavailable.
 
## 9. Connectors, nets and findings
 
### 9.1 What is modelled, and why
 
Every external connector is a list of pins. Each pin is a net. Each device that touches the net (a chip inside the machine, a pull-up on the board, a peripheral plugged in) contributes a **driver** with a value and a strength.
 
The purpose is understanding. The model should be able to answer "what is this pin connected to, and what happens when I plug that in?" for any machine and any device with a plug that fits.
 
Nets are followed **as far inward as the explanation needs**. If a joystick line reaches a CIA through the keyboard matrix, the model follows it there, because that path is the explanation. Purely internal buses with fixed, known drivers keep the cheaper owner model.
 
### 9.2 Values and resolution
 
Nets use the nine IEEE 1164 states:
 
| State | Meaning |
|---|---|
| `0`, `1` | Strongly driven low, high |
| `L`, `H` | Weakly driven low, high (pull-down, pull-up, or a weak output) |
| `Z` | Not driven |
| `X` | Strong conflict: two strong drivers disagree |
| `W` | Weak conflict: two weak drivers disagree, no strong driver |
| `U` | Uninitialised |
| `-` | Don't care (comparison only) |
 
Resolution, applied to all drivers on a net:
 
1. Any strong driver beats every weak driver.
2. Strong drivers that agree give that value. Strong drivers that disagree give `X`.
3. With no strong driver, weak drivers that agree give `L` or `H`; weak drivers that disagree give `W`.
4. With no driver at all the net is `Z`.
 
A reader sees `L` as 0 and `H` as 1. So a strong `0` against a weak `H` resolves cleanly to `0`, with no conflict and no finding. This is the ordinary case of a switch pulling down a line that a chip is holding high through a weak output.
 
### 9.3 Pin types and drive strength
 
Declared per pin in part and device descriptors.
 
| Type | Behaviour |
|---|---|
| `output` | Drives low and high at declared strengths |
| `open-drain` | Drives strong 0 or releases |
| `input` | Never drives; may have a declared pull |
| `bidir` | `output` or `input`, by direction register |
| `switch` | Connects the pin to a named net (usually ground) when closed; `Z` when open |
| `analogue` | Resistance or voltage (paddles, POT lines). Recorded as a declared quantity, not resolved |
| `power` | Supplies a voltage |
| `power-in` | Expects to be supplied with a voltage |
| `ground` | Ground |
| `nc` | Not connected |
 
**Drive strength** is declared separately for each direction on any `output` or `bidir` pin:
 
```
pa0: {type: bidir,
      low: strong, high: weak}
```
 
- `low: strong, high: strong` is conventional push-pull, and is the default.
- `low: strong, high: weak` covers the many period chips whose port outputs pull down firmly and up only weakly.
- A brief strong drive on a transition, where a chip has one, is declared as a behaviour id on the part, not as a pin type.
 
`power` and `power-in` are distinct so that a device's missing supply can be derived: a `power-in` pin that resolves to anything other than a `power` driver yields a `supply` finding.
 
### 9.4 Findings
 
A finding is a plain statement about the wiring, emitted when resolution turns up something worth explaining. The machine carries on running; a conflicted pin simply reads as `X`.
 
```
tick   net            kind       detail
5120   conn.joy1.pin1 contention cia1.pb0=0,
                                 pad.out=1
0      conn.joy1.pin7 supply     +5V here,
                                 pad.select
                                 there
3300   conn.joy1.pin1 shared     also keyboard
                                 matrix, pb0
```
 
| Kind | Meaning |
|---|---|
| `shared` | The pin reaches something else too, so activity on it has a second effect (joystick movement read as key presses) |
| `mismatch` | Machine and device assign different functions to the pin (swapped mouse axes, a button on a direction line) |
| `contention` | Two strong drivers disagree. Logic value is `X` |
| `supply` | A `power` pin meets a signal pin, or a `power-in` pin is not supplied |
| `unconnected` | The device expects something on a pin the machine leaves unconnected, or the reverse |
 
Each finding carries the **path**: the chain of nets and parts from the connector pin to whatever it reaches. That path is the explanation, and is what Code198x, the Vault and the 3D models can show.
 
Findings carry no severity and make no claim about damage.
 
### 9.5 Scenarios this must express
 
- **C64, joystick in port 1:** port lines share CIA lines with the keyboard matrix, so joystick movement produces key presses. `shared`. Verifiable on real hardware.
- **C64, joystick in port 2:** a switch pulls down a line the CIA is holding high through a weak output. Resolves to `0` with no contention, and a `shared` finding for the matrix.
- **Mega Drive pad in a C64 or Atari-style port:** same connector, different pin assignments for supply and select, and a pad that actively drives its outputs. Expected `supply`, `mismatch` and `contention`. Pinouts to be confirmed from schematics.
- **Amiga and Atari ST mice swapped:** same connector, quadrature signals on different pins. `mismatch`.
- **Spectrum +2A/+3 joystick ports with an Atari-standard stick:** different wiring from the standard. To be determined from schematics.
- **Expansion-port peripherals with partial address decoding** responding to the same port: `contention` on the data bus through the edge connector.
- **Hot-plugging** a device while powered: an attach event mid-trace.
 
The first two and the Mega Drive pad are worked through in `c64-control-ports-descriptor.md`.
 
### 9.6 Evidence
 
Every finding is derivable from schematics and pinouts, and checkable on real hardware with a multimeter or logic analyser. Descriptor entries for connector wiring should cite their source.
 
## 10. Input stream
 
Anything that enters the machine from outside is recorded so that two sources can be fed identically.
 
```
tick  domain  input        value
1200  master  key.matrix   row 3 = 0xFE
9000  master  joy1.stick   left+fire
0     master  disk.0       <image hash>,
                           start angle
7000  master  attach       joy1 <- <device id>
8500  master  detach       joy1
```
 
- Human inputs are events on ticks, expressed against the **device** (stick left), not the pin. The device descriptor turns that into pin drivers. This is what lets the same input be replayed through a different or incompatible device.
- Media is referenced by hash plus whatever start-up state matters (disk rotation angle, tape position).
- Reset, power, attach and detach are inputs too.
- A trace with no input stream is assumed to have none after `initial`.
 
## 11. Alignment
 
Two traces rarely start at the same instant. The header's `sync` names an event both can identify, for example:
 
- first opcode fetch after reset
- Nth vertical sync
- first write to a given register
 
The diff aligns on that event and may apply a declared fixed offset. With independent domains, each domain has its own sync. If sync cannot be found, that is reported as the result.
 
## 12. Descriptors
 
Descriptors are compositional. A machine is a board plus parts plus media plus attached devices.
 
```
machine:  c64-pal-250425
parts:
  cpu:    mos-6510
  video:  mos-6569r3
  sound:  mos-6581
  cia:    mos-6526 x2
clocks:   <as header>
frame:
  model:  fixed
  cycles_line: 63
  lines:  312
buses:
  cpu:    {owners: [cpu, vic],
           undriven: dont-care}
connectors:
  joy1:
    shell: de9-male
    pins:
      1: {net: joya0, to: cia1.pb0,
          also: [kbd.pb0]}
      5: {net: pot_ay, type: analogue,
          to: sid.poty, via: <switch>}
      6: {net: btna_lp, to: cia1.pb4,
          also: [kbd.pb4, vic.lp]}
      7: {type: power, volts: 5}
      8: {type: ground}
    source: <schematic reference>
```
 
Connector pin fields:
 
| Field | Meaning |
|---|---|
| `net` | Name of the net at this pin |
| `to` | The part pin it primarily connects to. The pin type and drive strength come from that part's descriptor |
| `also` | A list of anything else on the same net |
| `via` | A part the path passes through (an analogue switch, a buffer, a resistor), where that part can break or alter the connection |
| `type` | Given directly only where there is no `to` (supply, ground, analogue, nc) |
| `source` | Where the wiring was confirmed |
 
- **Part descriptors** hold chip-specific behaviour ids (contention pattern, bad-line rules, DMA slot table, revision quirks), pin types and drive strengths.
- **Media descriptors** cover cartridges (mapper, PRG/CHR sizes), Kickstart ROMs, expansions.
- **Device descriptors** cover peripherals: connector shell, pin types, and how device-level inputs (stick left, button A) map to pin drivers.
- A device can attach to any connector with a matching shell, whether or not the pinouts agree. Compatibility is a result of the simulation, not a precondition.
- The emulator's wiring code and trace headers reference the same files, as do Code198x's timing tables.
 
Frame figures held with reasonable confidence, all to be verified with the 198x tools before publishing:
 
| Machine | Per line | Lines | Notes |
|---|---|---|---|
| Spectrum 48K PAL | 224 T-states | 312 | 69,888 per frame |
| Spectrum 128K, +2 | 228 T-states | 311 | 70,908 per frame |
| Pentagon 128 | 224 T-states | 320 | 71,680, no contention |
| C64 PAL (6569) | 63 cycles | 312 | |
| C64 NTSC (6567R8) | 65 cycles | 263 | |
| C64 NTSC (6567R56A) | 64 cycles | 262 | |
| NES NTSC | 341 PPU dots | 262 | CPU = master/12, PPU = master/4; odd-frame dot skip |
| NES PAL | 341 PPU dots | 312 | CPU = master/16, PPU = master/5 |
| Amiga PAL | 227 colour clocks | 312 or 313 | long and short lines and frames to be specified |
 
Still to fill in: remaining Spectrum variants (16K, issue 2 vs 3, NTSC 48K, +2A/+2B/+3, Scorpion, Timex models, Next timing modes), Dendy, Amiga NTSC and chipset variants, and connector pinouts for every machine and device.
 
## 13. Comparison rules
 
1. Refuse if machine, parts, media or attached-device hashes differ (override with an explicit flag).
2. Refuse if clock phases differ, reporting it as a scenario mismatch.
3. Check the input streams match.
4. Align on `sync`, per domain.
5. Reduce both traces to the shared level and shared signal set.
6. Compare retirement streams where both traces have them.
7. At each sample point, compare values under each signal's undriven policy, and compare `bus.*.owner` first: a wrong owner is reported before a wrong value.
8. For nets, compare the resolved value, then the driver list where both sources provide one. A capture sees only the resolved logic level, so `L` matches 0 and `H` matches 1.
9. Compare findings streams: same kind, same net, same tick within the shared level.
10. For independent domains, compare crossing events in order.
11. Stop at the first divergence, or continue and collect up to N.
 
## 14. Output
 
One-line summary, then context:
 
```
DIVERGE master tick 1048213
  (frame 14, line 63, cycle 11)
  bus.cpu.owner: a=vic b=cpu
  last retired: $C012 LDA $D012
  last 16 ticks follow
```
 
Frame, line and cycle come from the descriptor when `frame: fixed` and from observed sync when `frame: observed`. Machine-readable JSON carries the same fields for CI and Debug198x.
 
A separate **findings report** lists every finding in a single trace, with paths, and needs no second trace. Attach device X to connector Y, run, and read what the wiring does.
 
## 15. Interfaces
 
- **CLI:** `record`, `import`, `diff`, `export`, `info`, `findings`.
- **MCP:** the same operations as tools, so Debug198x and AI sessions can request a diff and jump to the divergent tick.
- **CI:** a GitHub Action that runs golden-trace diffs on each core change.
 
## 16. Module-level traces
 
For FPGA-native machines (Spectrum Next, MEGA65), whole-machine HDL simulation is too slow to be routine. The same format covers a single module:
 
- `machine` names the module (for example `next.copper`).
- The signal table is that module's ports.
- A stimulus trace (an input stream) drives both the VHDL module and the matching Emu198x crate; the output traces are diffed.
 
## 17. Open questions
 
- Native binary layout: chunk size, index granularity, compression.
- Video: compare `video.pixel` as a signal, or per-frame hashes with a signal-level fallback on mismatch?
- Analogue quantities (SID filter, AY through a real machine, Vectrex beam, paddle resistance) do not fit a digital trace. Out of scope, or a separate tolerance-based comparison?
- Where do descriptors live so Emu198x, Trace198x and Code198x all read the same files?
- Descriptor file format (the examples here are YAML-like and illustrative).
- How is `held` bus behaviour specified so a capture, a netlist and an emulator can all report it comparably?
- Power-on state: how much is declared, how much is masked?
- Licence position when a golden trace is produced by running a GPLv3 HDL core.
- Licence and attribution for contributed captures in a public archive.
- How is a finding's path expressed so the Vault, the curriculum and the 3D models can all consume it?
- Are two strengths (strong, weak) enough, or do some machines need a third level between them?
 
## 18. First milestones
 
1. **Descriptors** for one configuration of each core system: Spectrum 48K, C64 PAL, NES NTSC, Amiga 500 PAL, including connector pinouts and pin types with sources cited. The C64 control ports are drafted, unverified, in `c64-control-ports-descriptor.md`.
2. **One small scenario per system**, chosen to hit that system's hard case:
   - Spectrum: contended memory access plus a floating-bus read.
   - C64: a bad line with sprite DMA active.
   - NES: a PPU register access during rendering, at a declared CPU/PPU alignment.
   - Amiga: a copper wait with the blitter taking cycles from the CPU.
3. **Emu198x emits** VCD plus sidecar header for all four scenarios, with a retirement stream. Revise this spec wherever a scenario does not fit.
4. **`diff`** working on two VCD inputs with mapping files, sync, ownership, undriven policies and retirement.
5. **First connector scenario and first capture:** C64 joystick in port 1 producing key presses. Device descriptor, nets, a `shared` finding with its path, and a real-hardware capture with provenance to compare against. This capture is the first entry in the archive (19.1).
6. **First mismatched device:** a Mega Drive pad in a C64 control port, producing findings from cited schematics.
7. **Paper exercise:** write headers and signal tables for SNES, Atari 2600, Vectrex and PlayStation scenarios. No code. Revise again.
8. **First external source per system:** SingleStepTests for the CPUs, then a netlist or decap-derived core where one exists.
9. **Native binary** with index and windowing, driven by the Amiga scenario.
10. **Module-level harness** in GHDL for one Spectrum Next module.
 
## 19. Vision
 
Aspirational. Nothing here is scheduled, and nothing above depends on it. It is recorded so that early decisions do not rule it out.
 
### 19.1 A public archive of real-hardware traces
 
The original machines are failing. Emulators preserve software; a capture of what a particular board revision did on its pins preserves the behaviour of the hardware itself. A public, citable archive of such captures, each with provenance, would be a preservation record in its own right, and useful to people who never use the 198x tools.
 
It is also something concrete to bring to computing museums: they hold machines the project will never own.
 
### 19.2 An open capture rig
 
A pass-through board for edge connectors, cartridge slots and CPU sockets that emits Trace198x directly. It makes any owner of a rare machine a possible contributor, and is what makes the archive practical.
 
### 19.3 Conformance for new cores and new hardware
 
A set of archive traces for a machine is a conformance suite. A new implementation, whether an Emu198x core, an FPGA core or a physical board, can be held to the same recorded behaviour, pin for pin.
 
This extends to individual parts. The ambition is to be able to say of a complex chip, a 68040 for example, that it is modelled well enough to manufacture something compatible.
 
What the archive gives towards that: functional behaviour at the pins across a large body of real software, plus the retirement stream from models that agree with those pins.
 
What it does not give by itself, and what would have to be added:
 
- **Sub-cycle timing.** A drop-in part must meet set-up, hold and delay figures in nanoseconds. This is why captures keep raw timestamps and the `timing` level is reserved.
- **Hidden state.** Caches, MMU and FPU behaviour show at the pins only indirectly, so the test programs must be written to expose them.
- **Electrical characteristics.** Levels, drive and loading come from datasheets and measurement, not from traces.
 
### 19.4 Future generations of the original machines
 
A successor machine can be defined honestly: it passes every original trace in compatibility mode, and documents its new features in the same format with the same standard of evidence. The Spectrum Next and MEGA65 show the appetite; this would give such machines a shared, testable definition of "compatible".
 
### 19.5 Causal debugging
 
With deterministic inputs and a retirement stream, a run can be replayed backwards. Select a pixel, a sound or a pin and walk the chain of causes back to the register write, the instruction and the Asm198x source line.
 
### 19.6 Automatic divergence hunting
 
Generate programs, run them through two sources, and shrink any disagreement to the smallest program that shows it. Each one becomes a test ROM.
 
### 19.7 Evidence-linked knowledge
 
Every timing and wiring claim in the Vault and the curriculum links to the trace or descriptor that supports it, using the project's linked-data work. A correction to a reference document carries its proof.
 
### 19.8 Traces as teaching material
 
Bus-ownership timelines, the beam racing the CPU, a cycle-budget view of a frame, findings paths shown on the 3D models. A learner's routine compared against a reference at trace level, with an AI tutor reading the diff over MCP.
 
### 19.9 Executable datasheets
 
One descriptor per chip and board that drives the emulator wiring, the trace names, the 3D model, the Vault page and, eventually, an HDL core.
 
### 19.10 Hardware archaeology
 
For machines with no documentation and no reference emulator: capture first, then infer behaviour from the traces.
 