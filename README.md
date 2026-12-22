# Band Heater PID Controller

**English** · [한국어](README.ko.md)

[![License: MIT](https://img.shields.io/github/license/jongsu-king/band-heater-pid)](LICENSE)
[![Latest release](https://img.shields.io/github/v/release/jongsu-king/band-heater-pid)](https://github.com/jongsu-king/band-heater-pid/releases/latest)
[![Windows installer](https://github.com/jongsu-king/band-heater-pid/actions/workflows/windows-installer.yml/badge.svg)](https://github.com/jongsu-king/band-heater-pid/actions/workflows/windows-installer.yml)

PID control of a 220 V, 400 W band (coil) heater with an Arduino Nano. The repository holds the firmware, the schematic, a 3D-printable enclosure and a PC program that records and analyses each run.

![Logger window during a two-step temperature program, with temperature and output charts, four thermocouple bars and the program table](docs/heater_log_program_en.png)

*The logger running a two-step program (80 °C, then 150 °C) on its virtual board at 30× speed. The curves come from an arbitrary thermal model, not from the real heater.*

> [!WARNING]
> This project switches 220 V mains. Do not omit the residual-current breaker, fuse, earth connection and over-temperature thermostat. Wire only with the plug pulled, and never leave the heater running unattended. Read [Status](#status) first: parts of this design have not been verified on hardware.

**Contents:** [Status](#status) · [What it does](#what-it-does) · [Hardware](#hardware) · [Firmware](#firmware) · [How the control works](#how-the-control-works) · [PC simulation](#pc-simulation) · [Logger](#logger) · [Repository layout](#repository-layout) · [Limits](#limits) · [Troubleshooting](#troubleshooting) · [Caution](#caution) · [License](#license)

## Status

| Item | Status |
|---|---|
| Firmware v1.4 | Compiles for the Nano, passes the PC simulation. Not verified with three real LCDs and the heater |
| Schematic rev 1.2 | Passes the project's own connectivity check. KiCad ERC not run |
| Enclosure (3D print) | Passes the interference check on the model. Not printed, so the fit is not verified |
| Logger | Verified with the virtual board. On the real board only connection and logging were checked (run, program and alarm were not) |
| Windows installer | Built, installed, self-tested and uninstalled on a GitHub Actions Windows runner. Not tried on a Windows PC with the real board connected |

![Earlier version of the logger connected to the real Nano, reading one thermocouple near room temperature with the output at zero](docs/heater_log_app_real.png)

*What has been seen on the real board: an earlier version of the logger, connected and recording room temperature. The heater was not run.*

## What it does

- **Temperature:** four type-T thermocouples, four MAX31856 modules (shared SPI, separate CS lines).
- **Output:** a solid-state relay (SSR, Autonics SRH1-1210), time-proportioned with a 2 s period.
- **Protection:** safety relay in series with the SSR, over-temperature cut-off, sensor fault detection, detection of a heater that does not respond, watchdog.
- **Display and buttons:** three 1602 I2C LCDs (0x27 control, 0x26 four thermocouples, 0x25 mains state) and four buttons. It also works with only the first LCD.
- **PC:** a serial logger with CSV records, live chart, statistics and step-response metrics, analysis charts, time-constant fit, temperature programs, PC alarms, comparison with past records, and reports. Korean and English screens.

The detailed documents (assembly guide, pin map, drawings) are in Korean. This page covers what is needed to understand the circuit, build the firmware and run the logger.

## Hardware

![Wiring diagram with four thermocouple modules, Arduino Nano, buttons and LCDs on the 5 V side, and breaker, fuse, switch, relay, SSR, thermostat and heater on the 220 V side](wiring_diagram.png)

*Wiring diagram, rev 1.2 (labels in Korean). Left box: 5 V side. Right box: 220 V side. A [PDF version](wiring_diagram.pdf) is in the repository.*

### Parts

| Part | Used for |
|---|---|
| Arduino Nano (ATmega328P, old bootloader) | Runs the firmware |
| MAX31856 module × 4, type-T thermocouple × 4 | Temperature input. The copper-coloured wire of type T is the + side |
| Autonics SRH1-1210 SSR | Switches the heater |
| 5 V relay module, high-level trigger (K1) | Safety relay, in series with the SSR |
| 1602 LCD with I2C backpack × 3 | Displays. Address pads: none = 0x27, A0 = 0x26, A1 = 0x25 (0x3F / 0x3E / 0x3D on PCF8574A backpacks, to be changed in the sketch) |
| Tact switch × 4 | SET, UP, DOWN, RUN, each between its pin and GND |
| 10 kΩ × 2 (R1, R2), 220 Ω (R3), LED | Pull-downs on the SSR and relay inputs so both stay off during reset, and the alarm LED |
| HLK-PM01 | 220 V to 5 V supply for the board, behind its own 0.5 A fuse (F2) |
| ELCB 2P 30 mA, 3.15 A fast ceramic fuse 5 × 20 (F1), 2-pole main switch, E-stop (NC), MOV 14D471K, KSD301 thermostat (NC, manual reset) | Protection on the 220 V side |

### 220 V path

```mermaid
flowchart TD
  P["220 V plug, L"] --> E["ELCB 2P 30 mA"] --> F1["Fuse F1 3.15 A"] --> SW["Main switch 2P"]
  SW --> ES["E-stop, NC"] --> K1["Safety relay K1<br/>COM to NO, pin D5"] --> SSR["SSR SRH1-1210<br/>pin D6"] --> TS["Thermostat KSD301<br/>NC, manual reset"] --> H["Heater 220 V 400 W"] --> N["N"]
  SW --> F2["Fuse F2 0.5 A"] --> PS["HLK-PM01, 5 V"]
  SW --- MOV["MOV 14D471K, L to N"]
  PE["Protective earth"] --- H
```

*Order of the parts in the live wire, from the module pin map ([docs/page2.png](docs/page2.png)). The main switch and the ELCB break both L and N. Protective earth goes to the metal body of the heater.*

Mains wire is 0.75 mm² or thicker; the 5 V signal wire is 26 AWG. The heater current passes through three devices that can each open it on their own: the relay, the SSR and the thermostat. An SSR usually fails in the closed state, and then the Arduino can no longer turn it off; the relay and the thermostat are there for that case. The thermostat does not depend on the firmware. The assembly guide says to choose one that opens 30 to 50 °C above the temperature you will use. KSD301-type bimetal thermostats usually go up to 250 °C, so a setpoint above about 200 to 220 °C needs another type, such as a capillary thermostat.

### Pins

| Function | Nano pin |
|---|---|
| MAX31856 SCK / SDO / SDI | D13 / D12 / D4 |
| MAX31856 CS (TC1–TC4) | D10 / D9 / D8 / D7 |
| SSR | D6 |
| Safety relay | D5 |
| Alarm LED | D11 |
| Buttons SET / UP / DOWN / RUN | A0 / A1 / A2 / A3 |
| LCD SDA / SCL | A4 / A5 |

### Schematic and drawings

![KiCad schematic rev 1.2 with the 220 V section on the left and thermocouple modules, Nano, buttons, LCDs and LED on the right](kicad/coil_heater_pid_rev1.2.png)

*Schematic rev 1.2. The KiCad source is [kicad/coil_heater_pid.kicad_sch](kicad/coil_heater_pid.kicad_sch).*

The seven-page document in `docs/` (one PDF, also as `page1.png` to `page7.png`) contains the Nano pin map, module pin map, wiring diagram, schematic, and dimensioned drawings of the lid, the base and the side walls.

### Enclosure

![Six views of the enclosure model: assembled, open base with breadboard space, thermocouple side, USB side, inside of the lid, and top view](case/control_box_preview.png)

*Enclosure model for the 5 V electronics: six breadboards, four thermocouple modules at one end, three LCDs and four buttons in the lid.*

The outside is 194.8 × 174.8 × 52.4 mm (55.4 mm with the lid). The STL files are in `case/control_box/`, and `case/print/control_box_P2S.3mf` is a Bambu Studio project for a P2S. The 220 V parts go into a separate box; this repository has no model for it.

![Print layout of the enclosure on two plates: the base on one, the lid and button bar on the other](case/print/plate_layout.png)

*Print layout. Slicer estimates in PLA: base about 3 h 45 min and 169 g, lid and button bar about 1 h 55 min and 77 g.*

![Renderings of a small cover for the Nano on a breadboard](case/nano_breadboard_cover_preview.png)

*A smaller cover for the Nano alone on a breadboard (`case/nano_breadboard_cover.stl`).*

## Firmware

### Uploading

1. Install the `LiquidCrystal I2C` library (Frank de Brabander) in the Arduino IDE.
2. Open `band_heater_pid/band_heater_pid.ino`.
3. Select Arduino Nano, processor ATmega328P (Old Bootloader), and upload.

`build/band_heater_pid.hex` is the compiled firmware. For a board whose automatic reset does not work, `upload_manual_reset.sh` (macOS) uploads that file and tells you when to press RESET.

### Buttons and displays

| Button | Action |
|---|---|
| RUN, held 1 s | Start |
| RUN, short press | Stop, or clear an alarm |
| SET | Enter the menu and go to the next item: setpoint, control sensor, Kp, Ki, Kd, output limit, auto-tune. Values are saved when the menu closes, or after 20 s without a press |
| UP / DOWN | Change the value. Repeats while held, ×10 after 3 s |

```text
LCD 1 (0x27)        LCD 2 (0x26)        LCD 3 (0x25)
SP150.0 PV148.7     1:148.7 2:132.1     R:ON  S:ON   45%
RUN  OUT 45% TC4    3:128.4 4>121.5     180W  123Wh 01:23
```

LCD 1 shows setpoint, measured temperature, state, output and the control sensor. LCD 2 shows the four thermocouples, with `>` at the control sensor and `--.-` for a channel that cannot be read. LCD 3 shows the relay, the SSR, the output, and the estimated power, energy and run time. Power and energy are not measured: they are the rated 400 W multiplied by the time the SSR was on.

### Serial commands

The board talks at 115200 baud and prints one line per second, for example `PV:148.70,SP:150.0,OUT:45.0,T1:148.70,T2:132.10,T3:128.40,T4:121.50`.

| Command | Meaning |
|---|---|
| `sp 150` | Setpoint in °C, 0–300. Saved to EEPROM |
| `spt 150` | Setpoint without writing the EEPROM (v1.4). The logger uses it for temperature programs, where the setpoint changes often |
| `kp 3`, `ki 0.01`, `kd 30` | PID gains |
| `out 100` | Output limit in %, 10–100 |
| `src 1~4/avg/max` | Control sensor: one thermocouple, the average, or the highest |
| `run`, `stop`, `tune`, `clear` | Start, stop, auto-tune, clear an alarm |
| `show`, `log 0/1`, `help` | Print the settings, turn the one-second line off or on, list the commands |

### Defaults

| Setting | Default | Where |
|---|---|---|
| Setpoint | 150 °C | `cfgDefaults` |
| Kp / Ki / Kd | 3.0 %/°C / 0.01 %/(°C·s) / 30 %·s/°C | `cfgDefaults` |
| Output limit | 100 % | `cfgDefaults` |
| Control sensor | TC1. The pin map of this device uses TC4 | `cfgDefaults` |
| Heater rating | 400 W, only for the power estimate | `HEATER_W` |
| Thermocouple chip and type | MAX31856, type T. MAX6675 and MAX31855 can be selected | `TC_CHIP`, `TC_TYPE` |
| Channel offsets | 0.0 °C each. Enter your own after comparing with a reference thermometer | `TC_OFFSET` |

## How the control works

```mermaid
flowchart LR
  TC["4 thermocouples<br/>read every 250 ms"] --> LP["Low-pass filter<br/>0.3 new + 0.7 old"] --> SRC["Control value<br/>TC1–4, average or max"]
  SRC --> PID["PID, every 1 s<br/>0 to output limit"] --> TP["Time-proportioning<br/>2 s window"] --> OUT["SSR"]
  LP --> SAFE["Fault checks"]
  SRC --> SAFE
  SAFE -->|fault| OFF["SSR off, then relay open,<br/>alarm until cleared"]
```

**PID** (`pidCompute`). The output in % is

```text
e   = SP - PV
out = Kp·e + I - Kd·dPV/dt        limited to 0 … output limit
I  += Ki·e·Δt                     Δt = 1 s, I limited to 0 … output limit
```

The derivative acts on the measured temperature, so a change of setpoint causes no spike. The integral stops while the output is at a limit and the error would push it further (anti-windup).

**Time-proportioning** (`updateSsr`). In every 2 s window the SSR is on for `out` % of the window. The relay stays closed for the whole run. When starting, the SSR waits 200 ms after the relay closes; when stopping, the SSR goes off before the relay opens. The relay contacts therefore do not switch the heater current in normal use.

**Auto-tune** (`tuneStep`, `tuneFinish`). A relay test switches the heater between the output limit and 0 at ±1 °C around the setpoint for four cycles and drops the first one. From the mean period Pu and amplitude a:

```text
Ku = 4d / (π·√(a² - h²))          d = half the output limit, h = 1 °C
Kp = 0.45·Ku    Ki = Kp / (2.2·Pu)    Kd = Kp·Pu / 6.3        (Tyreus-Luyben)
```

The gains are saved and the run continues with them.

**Faults.** Each one turns the SSR and the relay off, and the alarm stays until it is cleared.

| LCD text | Condition |
|---|---|
| `OVER TEMP!` | Any readable thermocouple at 350 °C or more, in any state, including stopped. Clearing is refused until all are below 340 °C |
| `SENSOR FAULT` | During a run or auto-tune, a thermocouple used for control fails three reads in a row. With `avg` or `max`, all four are used |
| `NO TEMP RISE` | Output at its limit for 240 s, more than 5 °C below the setpoint, and a rise of less than 2 °C. Typical causes: broken heater wire, thermocouple fallen out, SSR that does not switch on, reversed thermocouple |
| `TUNE TIMEOUT` | Auto-tune not finished within 2 h |

If the program hangs, the watchdog resets the board after 2 s. After any reset or power-up the board is in STOP with both outputs off.

## PC simulation

The firmware is compiled unchanged on the PC and run against four virtual MAX31856 chips and a thermal model.

```sh
c++ -std=c++17 -w -x c++ -I tools/sim/mock -I band_heater_pid tools/sim/sim.cpp -o tools/sim/sim_bin
./tools/sim/sim_bin        # one LCD
./tools/sim/sim_bin 3      # three LCDs
```

The output is in Korean. The last lines of the two runs say that 35 of 35 and 18 of 18 checks passed:

```text
9) 전체 구간 불변 조건
  [ok]   CS가 동시에 두 개 LOW가 된 적 없음 (SPI 버스 충돌 없음)
  [ok]   릴레이가 꺼진 상태에서 SSR이 켜진 적 없음
  [ok]   SSR이 켜진 채 릴레이가 열린 적 없음 (항상 SSR 먼저 OFF)

결과: 35개 중 35개 통과, 0개 실패
```

The three lines are invariants checked over the whole run: never two chip selects low at once, the SSR never on while the relay is off, and the relay never opened while the SSR is on. The simulation tests the program logic. Its thermal model is arbitrary, so it says nothing about how the real heater will respond.

## Logger

Nothing to install if you have [uv](https://docs.astral.sh/uv/). On Windows there is also an [installer](#windows-installer).

```sh
uv run heater_log.py --lang en          # in the browser
uv run heater_app.py --lang en          # in its own window
uv run heater_log.py --sim 30 --lang en # practice with a virtual board, no hardware
packaging/build_mac.sh                  # macOS application (dist/)
build_windows.bat                       # Windows program and installer (dist/, run on a Windows PC)
```

On macOS, `히터기록.command` (real board) and `히터기록_연습.command` (virtual board) do the same with a double click. From a source checkout, practice mode compiles the virtual board with `c++` when needed, so it needs a C++ compiler.

Opening the port resets the Nano, so start the logger before starting a run. After connecting, data is ignored until the board's boot message arrives, because old data left in the driver buffer has been seen coming in repeatedly.

A practice run of the program in the first picture wrote these lines to its event log (excerpt, times left out):

```text
Program started: 2 steps × 1 cycles, setpoint command spt
Step 1 reached: PV 79.09 °C
Stable: PV 80.79 ± 0.12 °C (setpoint 80.0, last 3 min)
Step 2 reached: PV 149.01 °C
Stable: PV 150.78 ± 0.12 °C (setpoint 150.0, last 3 min)
Program finished: heater off
```

### Functions

![Logger window with temperature chart, statistics of the visible range and the Response tab](docs/heater_log_screen_en.jpg)

*English screen with the Response tab (virtual board).*

| Part | What it does |
|---|---|
| Toolbar | New record, record folder, run / stop / clear alarm, marker, hold, clear cursors, save image / range CSV / statistics / report, big display, expand tabs, language, help |
| Language | Korean or English. Screen, dialogs, event log, reports and notifications change together. The choice is kept in `설정.json` |
| Chart | PV, SP, T1–T4, output. Drag to select a range, wheel to zoom, click for cursors A/B (difference and slope), manual Y range, hold |
| Statistics | Mean, SD (n−1), min, max, slope, mean power and energy (estimate) over the range. Saved as `_stats.tsv`; the range can be saved as CSV |
| Response | Rise time (10→90 %), overshoot, settling time (±1 °C, 60 s) and mean ± SD after settling for the most recent run |
| Cursors · Fit | Fits T∞ + ΔT·exp(−t/τ) between A and B to get the time constant τ and the final temperature T∞. Draws the fit and its continuation |
| Model | First-order plus dead-time model (K, τ, θ) fitted to output and PV in the visible range, drawn over the chart. Estimates the output needed to hold the setpoint |
| Analysis | Heating rate (moving slope), deviation PV−SP, channel spread, histogram, output vs temperature, temperature by position (enter the thermocouple coordinates to get the gradient and the conducted heat) |
| Program | Steps with setpoint, rate (°C/min) and hold time; cycles; named presets. The PC moves the setpoint with `spt`. If the PC or the program stops, the board keeps the last setpoint |
| PC alarms | Per-channel high limits and maximum channel spread. An alarm is recorded and, if you set it so, sends `stop`. They work only while the PC is running and do not replace the protection in the firmware |
| Stability check | During a run, PV within ±1 °C of the setpoint with a slope of 0.2 °C/min or less for 3 min is marked as stable and recorded (values can be changed). On macOS, notifications can be turned on for stable, program finished, alarm and connection lost |
| Records | List of past records; open one in the same tools or overlay it as dashed lines on the live chart |
| Report | Experiment info, settings, chart, tables (statistics, response, cursors, fit) and the event log in one HTML file |
| Settings | Kp, Ki, Kd, output limit, control sensor, auto-tune, heater rating (for the power estimate) |
| Other | Big number display; shortcuts: space = marker, h = hold, c = clear cursors, b = big display, ? = help |

![Analysis tab with the heating rate over time for the two ramps of the program](docs/heater_log_heating_rate_en.png)

*Analysis tab: heating rate of the same practice run. Both ramps were set to 10 °C/min.*

![Model tab with the fitted gain, time constant, dead time and R squared, and the model curve drawn over the temperature](docs/heater_log_model_en.png)

*Model tab: first-order plus dead-time fit. K, τ and θ here describe the virtual board, not a real heater. Check R² before using a fit: a range that starts in the middle of a ramp can give a meaningless result.*

### Record files

Records go to `밴드히터_기록` in the Documents folder (`~/Documents/밴드히터_기록`), four files per experiment. Practice records go to its `연습` subfolder.

| File | Contents |
|---|---|
| `.csv` | One row per second: `time, elapsed_s, PV_degC, SP_degC, OUT_pct, T1_degC, T2_degC, T3_degC, T4_degC, mode` |
| `_events.txt` | Run, stop, alarms, setting changes, commands sent, markers |
| `_raw.log` | Every line from the board, with the time it arrived |
| `_meta.json` | Experiment name, sample, notes, channel names, firmware version, PID settings at the start, column descriptions |
| `_stats.tsv`, `_part_*.csv`, `_graph_*.png`, `_report_*.html` | Only when saved from the screen: statistics, a range, an image, a report |

What you change on the screen (program steps, alarm limits, language) is kept in `설정.json` in the record folder.

### Command-line options

| Option | Meaning |
|---|---|
| `--port PORT` | Serial port (found automatically if omitted) |
| `--out FOLDER` | Record folder |
| `--name NAME` | Experiment name, added to the file names |
| `--sim 30` | Virtual board at 30× speed |
| `--lang ko`, `--lang en` | Language (the last choice if omitted) |
| `--http-port 8765` | First port to try for the page. It is served only on `127.0.0.1` |
| `--no-browser` | Do not open the browser |
| `--window` | Own window instead of the browser (needs pywebview; `heater_app.py` brings it) |

### Windows installer

Files of the [latest release](https://github.com/jongsu-king/band-heater-pid/releases/latest), v1.5:

| File | Contents |
|---|---|
| `Band-Heater-Logger-1.5-windows-x64-setup.exe` (11.8 MiB) | Installer for Windows 10 or 11, 64-bit |
| `SHA256SUMS.txt` | Checksum of the installer |
| `BUILD-INFO.txt` | Tool versions and file list of the build |

Python and uv are not needed. The steps, what gets installed, command-line options and troubleshooting are in [docs/INSTALL.en.md](docs/INSTALL.en.md). There is no macOS download; build the application with `packaging/build_mac.sh` or run the program with uv.

- The window uses the Microsoft Edge WebView2 Runtime (part of Windows 11 and up-to-date Windows 10); the installer tells you if it is missing.
- Installs for the current user by default, without administrator rights. It adds a Start menu entry and, if you tick it, a desktop icon. Uninstall from the apps list in Settings; the record folder is kept.
- The file is not code-signed, so SmartScreen warns on first run: choose `More info` → `Run anyway`.
- Practice mode (virtual board) is included. Notification-centre alerts are macOS only.

`build_windows.bat` builds it (PyInstaller makes `dist/HeaterLog/`, Inno Setup 6 packs it). The `Windows installer` workflow on GitHub Actions runs that file on a Windows runner, then runs the firmware simulation tests, the self-test with the virtual board, a silent install, the self-test from the installed copy and an uninstall, and keeps the installer as an artifact. Pushing a `v<version>` tag attaches it to a release. It has not been tried yet on a Windows PC with the real board connected.

## Repository layout

| Path | Contents |
|---|---|
| `band_heater_pid/` | Firmware (Arduino sketch) |
| `build/band_heater_pid.hex` | Compiled firmware, ready to upload |
| `kicad/` | Schematic source and pictures |
| `wiring_diagram.png` | Wiring diagram drawn with the shapes of the parts |
| `docs/` | Pin map, wiring and enclosure drawings (7-page PDF), installation guide, release notes, screenshots |
| `case/` | Enclosure STL files, Bambu Studio project |
| `heater_log.py`, `heater_log.html` | PC logger |
| `heater_app.py`, `packaging/`, `build_windows.bat` | Packs the logger as an application (macOS) and an installer (Windows) |
| `tools/` | Scripts that make the pictures, documents and models; PC simulation |
| `band_heater_guide.html` | Assembly and operating guide in Korean, matched to firmware v1.4 and schematic rev 1.2. Its wiring and checks have not been tried on the finished controller |
| `full_pinmap.html` | Pin map as a web page |

## Limits

- The untested parts are listed under [Status](#status). In particular, the complete controller has not been verified with the real heater.
- Setpoint 0–300 °C, cut-off at 350 °C. The limits follow the range of type T; other thermocouple types need changes in the sketch.
- The default gains are starting values. Use auto-tune or tune by hand for your own heater.
- Temperature programs and PC alarms need the PC. If the PC or the logger stops, the board keeps heating at the last setpoint.
- Power and energy are estimates from the rated power, not measurements.
- The Windows program is unsigned and has no automatic update.

## Troubleshooting

| Symptom | What to check |
|---|---|
| `SENSOR FAULT`, or `Can't start: sensor error` | Wiring of the thermocouple used for control, its CS line and the module's 5 V |
| `NO TEMP RISE` | Heater wire, thermocouple position and polarity, SSR, thermostat (it must be reset by hand after it trips), E-stop |
| An LCD stays blank | The boot messages say `# LCD1 ok` or `# LCD1 not found`. Check SDA = A4, SCL = A5, 5 V, GND and the address pads |
| Upload fails | Processor must be ATmega328P (Old Bootloader). Close the logger first, because it holds the port |
| The heater went off when the logger started | Opening the port resets the Nano. Start the logger first, then the run |
| The logger does not find the board | Charge-only USB cable, missing USB-serial driver, or the port is in use by the Arduino IDE serial monitor |

Windows-specific cases are in [docs/INSTALL.en.md](docs/INSTALL.en.md#troubleshooting). For anything else, open an [issue](https://github.com/jongsu-king/band-heater-pid/issues) with the firmware version, what happened, and the `_events.txt` and `_raw.log` of the record.

## Caution

This project switches 220 V. Do not omit the residual-current breaker, fuse, earth connection and over-temperature thermostat. Wire with the power unplugged.

The repository is the record of building one device. As the status table says, parts of it have not been verified on hardware.
If you build from it, check the circuit and settings yourself, and do not leave the heater running unattended.

## License

[MIT](LICENSE). Firmware, schematic, 3D models, documents and the PC program are all under the same terms. No warranty.
The LiquidCrystal I2C library used by the firmware is not included in this repository.
