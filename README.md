# mos-cia-8520

The MOS 8520 complex interface adapter, the Amiga's variant of the 6526, as a
Rust crate you can use on its own.

| Crate | Registry |
|---|---|
| [`emu198x-mos-cia-8520`](https://github.com/emu198x/mos-cia-8520/tree/main/crates/emu198x-mos-cia-8520) | [crates.io](https://crates.io/crates/emu198x-mos-cia-8520) |

Part of [Emu198x](https://emu198x.github.io/), a family of cycle-accurate
retro-computing emulators. The Amiga machines use it, one instance for CIA-A
and one for CIA-B.

## What it models

The crate models the Amiga's 8520. It has the 6526's register set:

- **Ports:** two 8-bit I/O ports with their data-direction registers, and
  timer output on PB6 and PB7.
- **Timers:** two 16-bit countdown timers, in one-shot and continuous modes,
  counting the E clock, CNT pulses, or Timer A underflows.
- **Time of day:** a 24-bit counter and alarm, with read latching.
- **Serial register:** the SDR and the SP interrupt, one whole byte at a time.
- **Interrupts:** the ICR with its mask, and the level-sensitive IRQ output.
- **FLAG:** the falling-edge input.

It follows the 8520 where it differs from the 6526. The time-of-day counter
is binary, not BCD. Any write to a time-of-day register halts it. Writing a
timer's high byte in one-shot mode starts it.

The crate knows nothing about the rest of the machine. The caller supplies
the E clock, the time-of-day and CNT pulses, and the pin levels.

It models a single 8520. The source does not distinguish chip revisions, and I
have not checked whether any revision behaves differently.

## Using it

```rust
use emu198x_mos_cia_8520::Cia8520;

let mut cia = Cia8520::new();
cia.write(0x0E, 0x01); // CRA: start Timer A
cia.phi2_pulse();
```

The [API documentation](https://docs.rs/emu198x-mos-cia-8520) is on docs.rs.

## How it is checked

Each row is a group of tests in
[`tests/`](https://github.com/emu198x/mos-cia-8520/tree/main/crates/emu198x-mos-cia-8520/tests).
"Reference emulators" means behaviour compared with WinUAE or vAmiga, which
are implementations, not measurements of hardware.

| Area | Checked against |
|---|---|
| Interrupt control register | *Amiga Hardware Reference Manual*, appendix F |
| Serial data register | *Amiga Hardware Reference Manual*, appendix F |
| Timer A and B modes | *Amiga Hardware Reference Manual*, appendix F and the 8520 datasheet, cross-referenced with WinUAE and vAmiga |
| Time of day and alarm | *Amiga Hardware Reference Manual*, appendix F |

Where vAmiga halts the time-of-day counter only on a write to TODHI, as a
6526 does, the test follows the manual, which says any write halts it.

No test here compares the crate with a recording from a real Amiga.

## Known accuracy bugs

Every Emu198x chip shares one issue tracker, in the
[emulator's repository](https://github.com/emu198x/emu198x/issues?q=is%3Aissue%20is%3Aopen%20label%3Achip%3Amos-cia-8520),
where this chip's issues carry the `chip:mos-cia-8520` label. This list was
last checked against it on 10 December 2026.

No accuracy bugs are open against this chip.

## Uncertainties

These are places where I don't know that the crate is right.

- **When a write stops the time-of-day counter.** The crate stops it on a
  write to any time-of-day register, as the *Amiga Hardware Reference
  Manual* says. vAmiga stops it only on a write to the high byte, which is
  how the 6526 behaves. The test follows the manual; I have no measurement
  from a real 8520 to say which is right.

## Not modelled

- **Bit-by-bit serial shifting.** The crate takes a whole byte at once. That
  is enough to deliver a keyboard scancode, and the tests do not cover
  shifting the register out bit by bit.
- **An input synchroniser on the time-of-day pins.** This is recorded in
  the Agnus crate's source, not this one: it says the CIA model has none,
  and that Agnus folds the measured delay into a single event instead.

## Reporting a difference from real hardware

Open an issue on
[emu198x/emu198x](https://github.com/emu198x/emu198x/issues/new/choose),
whether you use this crate on its own or inside the emulator. This
repository takes pull requests but not issues, so that every report is in
one place and nobody has to know which chip is at fault before filing.

The most useful reports name the Amiga model, include the program or register
sequence, and say what real hardware does and how you know: a manual page, a
recording, or a test from a suite such as vAmigaTS.

## Contributing

See the [contributing guide](https://github.com/emu198x/.github/blob/main/CONTRIBUTING.md).
A fix should cite the hardware source it follows and come with a test that
fails without it.

## Releases and licence

The crate is versioned on its own and bumps only when it changes; see the
[changelog](https://github.com/emu198x/mos-cia-8520/blob/main/crates/emu198x-mos-cia-8520/CHANGELOG.md).
Releases go through release-plz: merging its release pull request tags the
crate and publishes it.

Licensed GPL-2.0-or-later.
