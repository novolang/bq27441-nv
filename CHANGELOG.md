# Changelog

## 0.3.0 — 2026-11-24

The register reads and writes, and the bus set-up, are devices-nv's `RegPort` and `wiring_*` functions, and `Bq27441Port` is smaller by them.  The release depends on devices-nv 0.4.1.

### Breaking

- **`Bq27441Port` has the supertrait `RegPort` and no longer declares `read_regs` and `write_reg`.**  A type that implements `Bq27441Port` for a bus of its own moves those two methods, unchanged, into an `impl RegPort`.  *Migration:* with `use dev_bus.{ RegPort }`,

  ```novo
  impl RegPort for MyPort
      fn read_regs(self, reg: Int, n: Int, var dst: DevBytes) -> Bool [hw]
          ...
      fn write_reg(self, reg: Int, v: Int) -> Bool [hw]
          ...

  impl Bq27441Port for MyPort
      ...                      // the other methods stay where they are
  ```

  The package's own types are migrated.  A caller that holds one of them is unaffected.

### Deprecated

- `irq_level_of`, `word_read`: each is a one-line function over the method or the `wiring_*` function that replaces it, warns W1001 at a call with the replacement named, and is removed in the next release.  `Bq27441Port` itself is the driver's trait and stays.

### Changed

- The register helpers the module carried (`reg_read`, `reg_write`, `reg_update` over its port) are devices-nv's `RegPort` methods (`read_reg`, `write_reg_verified`, `update_reg_verified` and the others); the module calls them as `p.read_reg(reg)`.
- The bus set-up and the interrupt-level read are devices-nv's `wiring_i2c_setup`, `wiring_spi_setup` and `wiring_irq_level`, called with the part's rate and mode.
- `i2c_setup` stays a function of the module and is not deprecated: it sets the interrupt pin as an input with a pull-up (mode 2), which `wiring_i2c_setup` does not.  `word_read` is `read_reg16_le`.
- Image size on nrf52840-dk, `.text` plus read-only data, before and after: 18,644 bytes before and 18,596 after on the read-out (nrf52-qemu: 10,624 and 10,624).

## 0.2.0 — 2026-11-12

Moves off its stand-ins onto devices-nv 0.4.0 and embedded-hal-nv 0.4.0. The release depends on both.

- `remaining()` and `temperature()` on `Bq27441` are gone.
  `PowerManager.battery_capacity` answers the remaining and the full-charge
  capacity in mAh, and `PowerManager.battery_temperature` the temperature as
  a `TempMilliC`, where `temperature()` answered a bare `Int`.
- `battery_health()` answers `HealthOverheat` for Flags' OT, `HealthCold` for
  UT, `HealthGood` between them, and `HealthUnknown` when the part does not
  answer or BAT_DET is clear.
- `attach(bus, pins, w)` has no `BoardTimer`: the bus-free time after a
  packet and the waits go through `I2cBus.delay_us` and `delay_ms`.

## 0.1.0

The first release: a driver for TI's BQ27441-G1 single-cell fuel gauge on
an I2C bus.

- `Bq27441`, the type a board's device table builds, implementing the
  battery side of devices-nv's `PowerManager` and `Identifiable`, with its
  own methods for the voltage, the average current, the state of charge,
  the remaining capacity, the temperature, the Flags word, the seal and
  the configuration update.  The gauge supplies no rail.
- The standard commands as functions over `Bq27441Port`, a trait that a
  type holding a bus implements: voltage, temperature, internal
  temperature, average, standby and maximum-load current, power, state of
  charge, the four capacities, state of health with its status, OpConfig
  and Design Capacity.
- The Control subcommands as 1-byte packets, low byte then high byte, with
  the 66 microsecond bus-free time after every packet that the board's
  type waits; CONTROL_STATUS, DEVICE_TYPE, FW_VERSION, DM_CODE, CHEM_ID,
  BAT_INSERT, BAT_REMOVE, SET_HIBERNATE, CLEAR_HIBERNATE, SHUTDOWN_ENABLE,
  SHUTDOWN, TOGGLE_GPOUT, RESET; the unseal key written twice in a row and
  SEALED.
- The data memory in 32-byte blocks with the block checksum, most
  significant byte first, with the checksum read against the bytes before a
  block is written back, the 5 ms and 10 ms waits, and the checksum read
  back after the write; `checksum_after` is the technical reference's quick
  method.
- The configuration update of the technical reference's section 3.1 as
  `config_update`: unseal, CONFIG UPDATE mode, the design capacity, design
  energy, terminate voltage and taper rate and OpConfig as an option,
  SOFT_RESET, EXIT_RESIM or EXIT_CFGUPDATE, seal.  Fields that already hold
  the value are not written, and an error inside the mode still leaves it.
- Two async forms: `alert_arm` and `alert_disarm`, which arm the GPOUT pin
  on any `AsyncEdge` source for the falling edge, and `host_of`, which gives
  the host scheduler's `PowerManagerAsync` and waits for INITCOMP.
- The suite runs over a double of the gauge with its data memory and covers
  every line of `src/`.

### Known

- Hardware verification: NOT VERIFIED.  No board carries a BQ27441.
- The data sheet read is SLUSBH1C (revised December 2014), the brief names
  it SLUSBH2; the technical reference is SLUUAC9A (May 2015).
- The OpConfig and Design Capacity extended commands are read as little
  endian words, like the standard commands.  The data memory fields are
  most significant byte first.  Neither is verified on a part.
- The data sheet limits how often the standard commands may be issued; the
  sentence is garbled in the copy read, and the driver does not limit them.
- The calibration and learning subclasses, 8-bit and 32-bit data memory
  fields, and the -G2 and BQ27427 offsets are not implemented.
- No board's GPIO implements `AsyncEdge`, so `alert_arm` has no source on a
  board yet.
