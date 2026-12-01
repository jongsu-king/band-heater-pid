# Band Heater PID Controller

[한국어](README.md)

PID control of a 220 V, 400 W band (coil) heater with an Arduino Nano.

- Temperature: four type-T thermocouples, four MAX31856 (shared SPI, separate CS)
- Output: SSR (Autonics SRH1-1210), time-proportioned, 2 s period
- Protection: safety relay, over-temperature cut-off, sensor fault detection, no-response detection, watchdog
- Display: three 1602 I2C LCDs (0x27 control, 0x26 thermocouples, 0x25 mains state), four buttons
- PC: serial logger (CSV, live chart, statistics and step-response metrics, analysis charts, time-constant fit, temperature programs, PC alarms, comparison with past records, reports; Korean and English)

The detailed documents (assembly guide, pin map, drawings) are in Korean. This page covers what is needed to build the firmware and run the logger.

## Installing the logger (Windows)

<!-- On a new release, update the links and the numbers (version, size) in this section. -->
**[Download Band-Heater-Logger-1.5-windows-x64-setup.exe](https://github.com/jongsu-king/band-heater-pid/releases/download/v1.5/Band-Heater-Logger-1.5-windows-x64-setup.exe)** (version 1.5, 11.8 MiB, Windows 10 or 11, 64-bit)

The link downloads the installer directly. Python and uv are not needed.

1. Double-click the file. It is not code-signed, so "Windows protected your PC" (SmartScreen) appears. Choose `More info` → `Run anyway`.
2. Choose "Current user" (recommended) and accept the licence (MIT). Leave the rest at the defaults and click `Install`. Administrator rights are not needed.
3. On the last page, leave "Launch" ticked and click `Finish` to start the program. Later, start it from the Start menu: `Band Heater PID Logger` (`밴드 히터 PID 기록` on Korean Windows).
4. Plug in the board; the program finds the port itself and starts recording. Without a board, click `Practice mode` in the left panel to try the screen.

The screen starts in Korean; choose English in the language box at the top right. Start the program before starting a run, because opening the port resets the Nano.

| More | Where |
|---|---|
| Steps, what gets installed, uninstalling, troubleshooting | [docs/INSTALL.en.md](docs/INSTALL.en.md) |
| SHA-256 of the download | [SHA256SUMS.txt](https://github.com/jongsu-king/band-heater-pid/releases/download/v1.5/SHA256SUMS.txt); how to check it: [Checking the download](docs/INSTALL.en.md#checking-the-download) |
| Release notes and other versions | [Releases](https://github.com/jongsu-king/band-heater-pid/releases) |
| macOS | No installer. Run it with `uv run heater_app.py`, see [Logger](#logger) below |

The installer was built on a GitHub Actions Windows runner and checked there: install, self-test with the virtual board, uninstall. It has not yet been clicked through by a person on a real Windows PC, and not tried with the real board (COM port).

## Status

| Item | Status |
|---|---|
| Firmware v1.4 | Compiles for the Nano, passes the PC simulation. Not verified with three real LCDs and the heater |
| Schematic rev 1.2 | Passes the project's own connectivity check. KiCad ERC not run |
| Enclosure (3D print) | Passes the interference check on the model. Not printed |
| Logger | Verified with the virtual board. On the real board only connection and logging were checked (run, program and alarm were not) |

## Pins

| Function | Nano pin |
|---|---|
| MAX31856 SCK / SDO / SDI | D13 / D12 / D4 |
| MAX31856 CS (TC1–TC4) | D10 / D9 / D8 / D7 |
| SSR | D6 |
| Safety relay | D5 |
| Alarm LED | D11 |
| Buttons SET / UP / DOWN / RUN | A0 / A1 / A2 / A3 |
| LCD SDA / SCL | A4 / A5 |

## Firmware

Open `band_heater_pid/band_heater_pid.ino` in the Arduino IDE, select Arduino Nano (ATmega328P, Old Bootloader) and upload.
The LiquidCrystal I2C library is required.

Serial commands (115200): `sp 150`, `spt 150`, `kp 3`, `ki 0.01`, `kd 30`, `out 100`, `src 1~4/avg/max`, `run`, `stop`, `tune`, `clear`, `show`.
`spt` changes the setpoint without writing it to EEPROM (v1.4); the logger uses it for temperature programs.

## Logger

Nothing to install if you have [uv](https://docs.astral.sh/uv/).

```sh
uv run heater_log.py --lang en          # in the browser
uv run heater_app.py --lang en          # in its own window
uv run heater_log.py --sim 30 --lang en # practice with a virtual board, no hardware
packaging/build_mac.sh                  # macOS application (dist/)
build_windows.bat                       # Windows program and installer (dist/, run on a Windows PC)
```

The language can also be changed from the toolbar; the choice is kept in `설정.json` in the record folder.
Records go to `밴드히터_기록` in the Documents folder (`~/Documents/밴드히터_기록`), four files per experiment: `.csv` (one row per second), `_events.txt`, `_raw.log`, `_meta.json`.
Opening the port resets the Nano, so start the logger before starting a run.

![Logger](docs/heater_log_screen_en.jpg)

| Part | What it does |
|---|---|
| Toolbar | New record, record folder, run / stop / clear alarm, marker, hold, clear cursors, save image / range CSV / statistics / report, big display, language, help |
| Chart | PV, SP, T1–T4, output. Drag to select a range, wheel to zoom, click for cursors A/B, manual Y range, hold |
| Statistics | Mean, SD (n−1), min, max, slope, mean power and energy (estimate) over the range. Saved as `_stats.tsv`; the range can be saved as CSV |
| Response | Rise time (10→90 %), overshoot, settling time (±1 °C, 60 s) and mean ± SD after settling for the most recent run |
| Cursors · Fit | Fits T∞ + ΔT·exp(−t/τ) between A and B |
| Model | First-order plus dead-time model (K, τ, θ) fitted to the visible range |
| Analysis | Heating rate, deviation PV−SP, channel spread, histogram, output vs temperature, temperature profile along the rod |
| Program | Steps with setpoint, rate (°C/min) and hold time; cycles; named presets. The PC moves the setpoint with `spt` |
| PC alarms | Per-channel high limits and maximum channel spread. They work only while the PC is running and do not replace the protection in the firmware |
| Records | List of past records; open one in the same tools or overlay it on the live chart |
| Report | Experiment info, settings, chart, tables and the event log in one HTML file |

### Windows installer

Download `Band-Heater-Logger-<version>-windows-x64-setup.exe` from the [releases](https://github.com/jongsu-king/band-heater-pid/releases/latest) and run it. Python and uv are not needed. The steps, what gets installed, command-line options and troubleshooting are in [docs/INSTALL.en.md](docs/INSTALL.en.md).

- Windows 10 or 11, 64-bit. The window uses the Microsoft Edge WebView2 Runtime (part of Windows 11 and up-to-date Windows 10); the installer tells you if it is missing.
- Installs for the current user by default, without administrator rights. It adds a Start menu entry and, if you tick it, a desktop icon. Uninstall from the apps list in Settings; the record folder is kept.
- The file is not code-signed, so SmartScreen warns on first run: choose `More info` → `Run anyway`.
- Practice mode (virtual board) is included. Notification-centre alerts are macOS only.

`build_windows.bat` builds it (PyInstaller makes `dist/HeaterLog/`, Inno Setup 6 packs it). The `Windows installer` workflow on GitHub Actions runs that file on a Windows runner, then runs the firmware simulation tests, the self-test with the virtual board, a silent install, the self-test from the installed copy and an uninstall, and keeps the installer as an artifact. Pushing a `v<version>` tag attaches it to a release. It has not been tried yet on a Windows PC with the real board connected.

## Caution

This project switches 220 V. Do not omit the residual-current breaker, fuse, earth connection and over-temperature thermostat. Wire with the power unplugged.

The repository is the record of building one device. As the status table says, parts of it have not been verified on hardware.
If you build from it, check the circuit and settings yourself, and do not leave the heater running unattended.

## License

[MIT](LICENSE). Firmware, schematic, 3D models, documents and the PC program are all under the same terms. No warranty.
