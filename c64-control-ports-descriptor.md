# C64 control ports: draft descriptor
 
**Status:** draft 0.1, 10 December 2026. Written against Trace198x spec 0.4 (sections 9, 10 and 12).
 
**Evidence status:** everything here is from general knowledge of the C64 and has **not yet been checked against a schematic, a datasheet or the 198x tools**. Each block lists what to confirm. Nothing should be published or cited until those checks are done.
 
File format is illustrative (YAML-like). The spec has not fixed one.
 
## 1. What this covers
 
- The two 9-pin control ports on a C64, as nets, followed inward to CIA 1, the keyboard matrix, the VIC-II light pen input and the SID paddle inputs.
- Two device descriptors: a standard switch joystick, and a Mega Drive three-button pad as the first mismatched device.
- The findings each combination should produce, as test expectations for milestones 5 and 6.
 
Not covered: the filter components on the port lines, and anything analogue beyond naming the POT path.
 
## 2. Machine side
 
```
machine: c64-pal-250425
connectors:
 
  joy1:                # CONTROL PORT 1
    shell: de9-male
    pins:
      1: {net: joya0, to: cia1.pb0,
          also: kbd.pb0}
      2: {net: joya1, to: cia1.pb1,
          also: kbd.pb1}
      3: {net: joya2, to: cia1.pb2,
          also: kbd.pb2}
      4: {net: joya3, to: cia1.pb3,
          also: kbd.pb3}
      5: {net: pot_ay, type: analogue,
          to: sid.poty, via: u28.sw}
      6: {net: btna_lp, to: cia1.pb4,
          also: [kbd.pb4, vic.lp]}
      7: {type: power, volts: 5}
      8: {type: ground}
      9: {net: pot_ax, type: analogue,
          to: sid.potx, via: u28.sw}
 
  joy2:                # CONTROL PORT 2
    shell: de9-male
    pins:
      1: {net: joyb0, to: cia1.pa0,
          also: kbd.pa0}
      2: {net: joyb1, to: cia1.pa1,
          also: kbd.pa1}
      3: {net: joyb2, to: cia1.pa2,
          also: kbd.pa2}
      4: {net: joyb3, to: cia1.pa3,
          also: kbd.pa3}
      5: {net: pot_by, type: analogue,
          to: sid.poty, via: u28.sw}
      6: {net: btnb, to: cia1.pa4,
          also: kbd.pa4}
      7: {type: power, volts: 5}
      8: {type: ground}
      9: {net: pot_bx, type: analogue,
          to: sid.potx, via: u28.sw}
```
 
### Inward paths
 
| From | Reaches | Consequence |
|---|---|---|
| Port 1 pins 1-4, 6 | CIA 1 port B, bits 0-4 | Port B is the side the keyboard scan **reads**. A joystick line pulled low looks like a key held down. |
| Port 2 pins 1-4, 6 | CIA 1 port A, bits 0-4 | Port A is the side the keyboard scan **drives**. A joystick line pulled low selects that matrix line whatever the CIA is outputting. |
| Port 1 pin 6 | VIC-II light pen input | Fire on port 1 also triggers the light pen latch. Port 2 has no such path. |
| Pins 5 and 9, both ports | SID POTY and POTX, through an analogue switch | Only one port's paddles reach the SID at a time. The switch is controlled by CIA 1 port A bits 6 and 7, which are also keyboard scan lines. |
 
### To confirm
 
- Pin assignments and net names, from the board schematic for each revision (250407, 250425, 250466, 250469). Assumed identical across revisions.
- Which CIA 1 port bits select which port's paddles.
- Reference designator of the analogue switch (`u28` above is a placeholder).
- Whether "row" or "column" is the right word for each CIA port in the matrix. Sources differ, so the descriptor uses `kbd.pa<n>` and `kbd.pb<n>` instead.
 
## 3. CIA 1 port pins
 
```
part: mos-6526
pins:
  pa0..pa7: {type: bidir,
             low: strong, high: weak}
  pb0..pb7: {type: bidir,
             low: strong, high: weak}
```
 
**This exposes a gap in spec 0.4.** Section 9.3 offers `push-pull` (strong both ways) and `open-drain` (strong low or released). A CIA port output is neither: it pulls low firmly and pulls high only weakly. With `push-pull`, a joystick switch closing on a line the CIA is driving high would resolve to `X`. On a real machine the switch wins and the line reads low, which is exactly why a port 2 joystick works at all.
 
Proposed addition to the spec: let a pin declare its low and high drive strengths separately, as above. In nine-state terms the pin then drives `0` or `H`, and a switch to ground resolves to `0`.
 
### To confirm
 
- Port output structure of the 6526 from the datasheet, including whether port B behaves differently from port A, and any brief strong pull-up on a low-to-high transition.
- Whether the 8521 (later boards and the C128) differs.
 
## 4. Device: standard switch joystick
 
```
device: joystick-switch-de9
shell: de9-female
pins:
  1: {type: switch, to: ground,
      input: up}
  2: {type: switch, to: ground,
      input: down}
  3: {type: switch, to: ground,
      input: left}
  4: {type: switch, to: ground,
      input: right}
  5: {type: nc}
  6: {type: switch, to: ground,
      input: fire}
  7: {type: nc}
  8: {type: ground}
  9: {type: nc}
```
 
A `switch` pin drives strong `0` when closed and `Z` when open. This also wants adding to spec section 9.3, since it is the commonest peripheral pin there is.
 
### Expected findings: joystick in port 1
 
| Pin | Kind | Path |
|---|---|---|
| 1-4 | `shared` | pin, CIA 1 PB0-3, keyboard matrix |
| 6 | `shared` | pin, CIA 1 PB4, keyboard matrix; and pin, VIC-II light pen input |
 
Expected behaviour to verify, in Emu198x and then on a real machine: with BASIC at the ready prompt, moving the stick types characters. The commonly cited mapping is up = `1`, down = left-arrow, left = CTRL, right = `2`, fire = space. Treat that mapping as a claim to test, since it depends on how the KERNAL scan resolves a line that is low for every scan position.
 
### Expected findings: joystick in port 2
 
| Pin | Kind | Path |
|---|---|---|
| 1-4, 6 | `shared` | pin, CIA 1 PA0-4, keyboard matrix |
 
Expected behaviour: nothing is typed when idle, but holding a direction while pressing certain keys produces wrong or extra characters, because the joystick is selecting a scan line the KERNAL did not.
 
This is the capture for milestone 5: port 1, stick moved through all five inputs at the ready prompt, recording both control ports, CIA 1 ports A and B, and the retirement stream.
 
## 5. Device: Mega Drive three-button pad
 
```
device: megadrive-pad-3button
shell: de9-female
pins:
  1: {type: push-pull, input: up}
  2: {type: push-pull, input: down}
  3: {type: push-pull,
      select_high: left,
      select_low: always-0}
  4: {type: push-pull,
      select_high: right,
      select_low: always-0}
  5: {type: power-in, volts: 5}
  6: {type: push-pull,
      select_high: b,
      select_low: a}
  7: {type: input, role: select}
  8: {type: ground}
  9: {type: push-pull,
      select_high: c,
      select_low: start}
internal: 2-to-1 multiplexer,
          outputs active low
```
 
### Expected findings: pad in a C64 port
 
| Pin | Kind | Detail |
|---|---|---|
| 5 | `supply` | The pad takes its supply here. The C64 has an analogue paddle input here, so the pad has no proper supply. |
| 7 | `supply` | The C64 supplies +5V here. The pad has its select input here, so select is held high permanently. |
| 9 | `mismatch` | The pad drives a button output here. The C64 has an analogue paddle input here. |
| 1-4, 6 | `contention` | The pad drives these lines high and low. So does CIA 1 on port 2, and so does the keyboard matrix path on port 1. Whenever they disagree the net is `X`. |
| 3, 4, 6, 9 | `mismatch` | With select held high the pad only ever reports left, right, B and C. A and Start cannot be read. |
 
One thing the model cannot show: the pad may still partly operate, powered through its select input instead of its supply pin. That is an analogue effect outside the spec's scope. The `supply` finding on pin 5 states the fact (no supply where the device expects one) and stops there.
 
### To confirm
 
- Mega Drive pad pinout and multiplexer part, from a controller schematic.
- Whether the six-button pad needs its own descriptor (it changes behaviour on repeated select pulses, which a C64 never sends).
 
## 6. What this draft changes elsewhere
 
1. **Spec section 9.3:** add separate low and high drive strengths per pin, and a `switch` pin type.
2. **Spec section 9.3:** add `power-in`, so a device's supply input is distinct from a machine's supply output. Without it the pin 5 finding cannot be derived.
3. **Spec section 12:** allow `also:` to hold a list, and `via:` for a path through a switch or buffer.
4. **Emu198x:** the C64 core needs control-port lines and the keyboard matrix resolved as shared nets on CIA 1, if it does not already do so.
 
## 7. Verification checklist
 
- [ ] Pinouts confirmed against board schematics, with references added to the descriptor.
- [ ] 6526 port structure confirmed against the datasheet.
- [ ] Paddle select bits confirmed.
- [ ] Port 1 key mapping reproduced in Emu198x.
- [ ] Port 1 key mapping captured from a real C64, with provenance.
- [ ] Port 2 phantom-key behaviour reproduced in Emu198x and on a real machine.
- [ ] Mega Drive pad pinout confirmed against a controller schematic.
 