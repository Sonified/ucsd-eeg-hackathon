# DIY Wireless BCI: A Comprehensive Guide

> Building a brain-computer interface from scratch -- hardware, firmware, web software, and everything in between.

---

## Table of Contents

1. [Overview](#overview)
2. [EEG Signal Acquisition Chips](#eeg-signal-acquisition-chips)
3. [Open-Source Hardware Projects](#open-source-hardware-projects)
   - [Research-Grade Platforms](#research-grade-platforms)
   - [Budget / Beginner-Friendly](#budget--beginner-friendly)
4. [Wireless Transmission Architectures](#wireless-transmission-architectures)
5. [Cost Breakdown: DIY vs. Commercial](#cost-breakdown-diy-vs-commercial)
6. [Web-Based EEG Software](#web-based-eeg-software)
   - [JavaScript Libraries](#javascript-libraries)
   - [Backend / Middleware](#backend--middleware)
   - [Web Streaming Architectures](#web-streaming-architectures)
7. [Feasibility, Challenges & Safety](#feasibility-challenges--safety)
8. [Hackathon Game Plan](#hackathon-game-plan)
9. [Notable GitHub Repos & Resources](#notable-github-repos--resources)
10. [Tutorials & Learning Resources](#tutorials--learning-resources)

---

## Overview

A brain-computer interface (BCI) reads electrical activity from the brain (EEG -- electroencephalography) and translates it into data that software can act on. Commercial BCI headsets cost $250--$1,000+, but the open-source ecosystem has matured to the point where a functional wireless EEG system can be built from scratch for as little as $40--65.

The core architecture of any DIY wireless BCI:

```
[Electrodes on scalp]
       |
[Analog Front-End / ADC chip]  -- amplifies & digitizes microvolt-level brain signals
       |
[Microcontroller (ESP32)]      -- reads digital data via SPI, streams wirelessly
       |
[Wireless link (BLE or WiFi)]
       |
[Computer / Browser]           -- visualizes, processes, classifies
```

The ESP32 is the ideal microcontroller for this: it has built-in BLE and WiFi, enough processing power for real-time sampling, SPI for talking to ADC chips, and costs $10--15.

---

## EEG Signal Acquisition Chips

EEG signals are incredibly small -- 10 to 100 microvolts. The chip that amplifies and digitizes these signals is the most critical component.

| Chip | Channels | Resolution | Notes | Approx. Price |
|------|----------|------------|-------|---------------|
| **ADS1299** | 8 | 24-bit | The gold standard for EEG. Built-in programmable gain amplifier, bias drive, input protection. Used by OpenBCI, Cerelog, and most serious projects. | $36--86 |
| **ADS1299-4** | 4 | 24-bit | Same quality as ADS1299, fewer channels | ~$36 |
| **MCP3912** | 4 | 24-bit | Budget alternative, simpler interface, less EEG-specific features | ~$5--8 |
| **ADS1115** | 4 (muxed) | 16-bit | Very basic, single-channel practical use. Lacks noise performance for clean EEG. | ~$2--5 |
| **AD8232** | 1 | Analog output | Designed for ECG (heart), marginal for EEG's microvolt signals | ~$5--10 module |
| **BioAmp EXG Pill** | 1 | Depends on MCU ADC | Complete analog front-end on a tiny board. Easiest beginner path. Based on TL074 op-amp. | ~$25--30 |

**Recommendation:** For serious EEG work, the ADS1299 is the clear winner. For a quick hackathon prototype, the BioAmp EXG Pill gives you a working single-channel setup with minimal complexity.

---

## Open-Source Hardware Projects

### Research-Grade Platforms

#### Cerelog ESP-EEG
- **Channels:** 8 (24-bit, ADS1299)
- **MCU:** ESP32-WROOM-DA
- **Wireless:** WiFi (better bandwidth than BLE for 8 channels)
- **Features:** True closed-loop active bias (DRL) for 60Hz noise cancellation
- **Streams to:** BrainFlow, OpenBCI GUI, Lab Streaming Layer (LSL)
- **Price:** $299 (intro), MSRP $499
- **Open source:** Firmware + schematics
- **GitHub:** https://github.com/Cerelog-ESP-EEG/ESP-EEG
- **Safety note:** Must use laptop on battery power (no mains) due to lack of galvanic isolation

#### OpenBCI Cyton
- **Channels:** 8 (expandable to 16 with Daisy module), ADS1299, 24-bit
- **MCU:** PIC32 + RFduino for wireless (proprietary dongle)
- **Price:** ~$999 board only, $1,249+ with accessories
- **Headset:** Ultracortex Mark IV -- open-source 3D-printable headset with dry electrodes
- **GitHub:** https://github.com/OpenBCI

#### OpenBCI Ganglion
- **Channels:** 4
- **Price:** ~$499
- Lower cost entry point into the OpenBCI ecosystem

#### HackEEG
- **MCU:** Arduino Due-based
- **Chip:** ADS1299
- **Open source hardware**, designed for experimenters
- **Available on:** https://www.crowdsupply.com/starcat/hackeeg

#### FreeEEG32
- **Channels:** 32 -- the most channels of any open-source board
- **Available on:** https://www.crowdsupply.com/neuroidss/freeeeg32

#### PiEEG
- **Form factor:** Raspberry Pi shield
- **Chip:** ADS1299, 4 or 8 channels
- **Price:** $250 (4ch) / $350 (8ch)
- **Integration:** BrainFlow, Python scripting
- **Website:** https://pieeg.com

#### OpenEEG (Legacy)
- The original open-source EEG project (2004)
- 10-bit ADC, only 2 channels
- Largely superseded but historically important

---

### Budget / Beginner-Friendly

#### BioAmp EXG Pill (Upside Down Labs)
- **Type:** Single-channel analog front-end
- **Size:** 25.4 x 10mm (pill-sized)
- **Works with:** ANY Arduino, ESP32, or Raspberry Pi with an ADC
- **Based on:** TL074 op-amp
- **Records:** EEG, EMG, ECG, EOG
- **Price:** ~$25--30 (single), ~$50--60 (Explorer Pack with 2 units + electrodes)
- **GitHub:** https://github.com/upsidedownlabs/BioAmp-EXG-Pill
- Excellent Arduino tutorials and step-by-step Instructables

#### ESP32 EEG (Hackaday Project)
- **Channels:** 4
- **ADC:** MCP3912 (24-bit)
- **MCU:** ESP32
- **Wireless:** WiFi streaming via UDP/TCP
- **Sampling:** 200Hz, 16-bit effective resolution
- **Firmware:** MicroPython
- **Cost:** ~$20--30 per board
- **Hackaday:** https://hackaday.io/project/178007-esp32-eeg

#### AURA BCI
- **Hardware:** ESP32 + ADS1299
- **Features:** ML-driven mental state mapping, claims 93% accuracy
- **GitHub:** https://github.com/kalpthakkar/AURA-EEG-based-BCI

---

## Wireless Transmission Architectures

### Pattern A: ESP32 WiFi (Recommended for Multi-Channel)

```
[ADS1299] --SPI--> [ESP32] --WiFi/TCP/UDP--> [Laptop running Python/BrainFlow]
```

- Best bandwidth: 8 channels x 24-bit x 250 SPS works comfortably over WiFi
- Used by: Cerelog ESP-EEG, ESP32 EEG Hackaday project
- Can stream to LSL, BrainFlow, or a custom WebSocket server
- Can also have the ESP32 host its own WebSocket server that browsers connect to directly

### Pattern B: ESP32 BLE (Best for 1--4 Channels)

```
[ADC/AFE] --SPI/I2C--> [ESP32] --BLE--> [Phone/Laptop]
```

- BLE bandwidth is limited: practical max ~180 Hz on 4 channels
- Optimization: send only 16 most significant bits (LSB 8 bits are noise anyway)
- Works with Chrome's Web Bluetooth API -- no backend needed
- Used by: Open_EEG-ESP32, BioAmp + ESP32 projects

### Pattern C: Classic Bluetooth Serial (HC-05/HC-06)

```
[Arduino + AFE] --UART--> [HC-05] --Bluetooth SPP--> [PC]
```

- Higher bandwidth than BLE but NOT supported by Web Bluetooth
- Older approach, being replaced by ESP32's built-in wireless
- Requires a native app or desktop serial bridge

### Pattern D: USB + WiFi Relay

```
[EEG board] --USB--> [Raspberry Pi] --WiFi--> [Laptop/Browser]
```

- Used by PiEEG; Pi acts as both processor and wireless bridge
- More components but very flexible

### ESP32 BLE Bandwidth Reality Check

| Channels | Sample Rate | BLE Feasible? |
|----------|------------|---------------|
| 1--2 | 250 Hz | Yes, comfortable |
| 4 | 200 Hz | Yes, at the limit |
| 4 | 800 Hz | No -- use WiFi |
| 8 | 100 Hz | Marginal |
| 8 | 250 Hz | No -- use WiFi |

**Bottom line:** For a hackathon with 1--2 channels, BLE at 250 Hz is easy and lets you use Web Bluetooth in the browser. For 4+ channels at higher sample rates, use WiFi.

---

## Cost Breakdown: DIY vs. Commercial

### Cheapest Possible DIY (1 Channel, Hackathon-Viable)

| Part | Cost |
|------|------|
| BioAmp EXG Pill | $25--30 |
| ESP32 dev board | $10--15 |
| Gel electrodes (pack of 10) | $5--10 |
| Electrode cables + jumper wires | $5--10 |
| **Total** | **~$40--65** |

### Mid-Range DIY (4 Channels)

| Part | Cost |
|------|------|
| ESP32 + MCP3912 custom PCB (Hackaday design) | $20--30 |
| Dry electrodes (Ag/AgCl spring-loaded) | $20--40 |
| 3D-printed headband (PLA/TPU) | $5--10 materials |
| Cables, connectors, LiPo battery | $15--25 |
| **Total** | **~$60--105** |

### Pre-Built Open Source Boards

| Board | Cost |
|-------|------|
| BioAmp EXG Pill Explorer Pack (2ch) | ~$50--60 |
| PiEEG 4-channel + Raspberry Pi | ~$300--325 |
| Cerelog ESP-EEG 8-channel | $299 |
| PiEEG 8-channel | $350 |

### Commercial Comparison

| Device | Channels | Price | Open Source |
|--------|----------|-------|------------|
| NeuroSky MindWave | 1 | ~$100 | No |
| Muse 2 | 4 | ~$250 | No |
| Emotiv Insight | 5 | $499 | No |
| OpenBCI Ganglion | 4 | $499 | Partially |
| Emotiv EPOC X | 14 | $999 (+subscription) | No |
| OpenBCI Cyton | 8 | $999--1,249 | Partially |

**The takeaway:** A DIY single-channel build costs 60--75% less than even the cheapest commercial option. The Cerelog ESP-EEG at $299 delivers 8 research-grade channels for less than a third of the OpenBCI Cyton's price.

---

## Web-Based EEG Software

### JavaScript Libraries

#### bci.js
- Full EEG signal processing + machine learning in JavaScript
- FFT, band power extraction, CSP, LDA, ICA
- Works in browser (via CDN or webpack) and Node.js
- **npm:** `npm install bcijs`
- **CDN:** `https://cdn.jsdelivr.net/npm/bcijs@1.8.0/dist/bci.min.js`
- **Website:** https://bci.js.org
- **GitHub:** https://github.com/pwstegman/bci.js

#### muse-js / web-muse
- Web Bluetooth connection to Muse headsets directly in Chrome
- **Original:** https://github.com/urish/muse-js (`npm install muse-js`)
- **Maintained fork:** https://github.com/itayinbarr/web-muse
- **Vanilla JS (no deps):** https://github.com/Respiire/MuseJS

#### EEGEdu
- Interactive browser-based EEG tutorials using Web Bluetooth + Muse
- Built with React + Chart.js -- excellent reference implementation
- **Live:** https://eegedu.com
- **GitHub:** https://github.com/kylemath/EEGEdu

---

### Backend / Middleware

#### BrainFlow
- The Swiss army knife of biosensor SDKs
- Uniform API for 20+ boards: OpenBCI, Muse, PiEEG, Cerelog, Neurosity, EmotiBit, and more
- Language bindings: Python, C++, Java, C#, Julia, Matlab, R, TypeScript, Rust
- Has a "Streaming Board" mode that accepts data from any custom source
- Can stream data via sockets for a web frontend to consume
- **GitHub:** https://github.com/brainflow-dev/brainflow
- **Docs:** https://brainflow.readthedocs.io

#### Lab Streaming Layer (LSL)
- Standard protocol for real-time biosignal streaming and synchronization
- Used by Cerelog, OpenBCI, and most research setups
- Can bridge to WebSocket for browser consumption
- **GitHub:** https://github.com/sccn/labstreaminglayer

#### Timeflux
- Real-time biosignal processing framework (Python)
- Plugin architecture for acquisition, processing, visualization
- **Website:** https://timeflux.io

---

### Web Streaming Architectures

#### Option A: Web Bluetooth (Simplest -- No Backend)

```
[ESP32 w/ BLE GATT service] --BLE--> [Chrome Web Bluetooth API] --JS--> [bci.js + Canvas/Chart.js]
```

- ESP32 advertises a BLE GATT service with an EEG data characteristic
- Browser connects directly via Web Bluetooth API (Chrome only)
- bci.js handles FFT, filtering, band power extraction client-side
- **Pros:** No backend, fully wireless, simplest deployment
- **Cons:** BLE bandwidth limits (1--4 channels), Chrome-only
- **Best for:** Hackathon demos, single-channel builds

#### Option B: ESP32 WiFi + Hosted WebSocket Server

```
[ADS1299] --SPI--> [ESP32 running WebSocket server] --WiFi--> [Browser connects to ESP32's IP]
```

- ESP32 hosts a tiny web server + WebSocket endpoint
- Browser connects directly to ESP32's local IP address
- Most self-contained approach -- ESP32 can even serve the HTML/JS
- **Pros:** No laptop-side backend, higher bandwidth than BLE
- **Cons:** ESP32 memory limits constrain page complexity

#### Option C: BrainFlow + Python + WebSocket (Most Flexible)

```
[EEG board] --USB/WiFi--> [Python BrainFlow] --WebSocket--> [Browser JS frontend]
```

- Python backend collects data from any BrainFlow-supported board
- Runs FFT, filtering, and feature extraction server-side
- Streams processed data to browser via WebSocket (e.g., Flask-SocketIO)
- Frontend: Chart.js, D3.js, or custom Canvas rendering
- **Pros:** Supports any board, full Python ML ecosystem available
- **Cons:** Requires a laptop running the Python relay

#### Option D: Web Bluetooth (Muse-Specific)

```
[Muse headset] --BLE--> [Chrome Web Bluetooth via muse-js] --JS--> [bci.js + visualization]
```

- If you already have a Muse headband, this is the fastest path
- Zero hardware to build -- pure software project
- muse-js or web-muse handles the BLE protocol

---

## Feasibility, Challenges & Safety

### How Hard Is This?

| Approach | Difficulty | Timeline |
|----------|-----------|----------|
| BioAmp EXG Pill + ESP32 (1 channel) | Moderate | Buildable in a weekend |
| ESP32 + MCP3912 (4 channels) | Hard | Week+ with PCB design |
| Custom ADS1299 board | Very Hard | Weeks-months, requires PCB expertise |
| Buy Cerelog + write software | Easy | Weekend for full stack |

For a hackathon, the BioAmp path or buying a Cerelog are the realistic options. Designing a custom ADS1299 PCB is a multi-week project -- the chip is a TQFP-64 package requiring careful analog layout.

### Signal Quality Realities

- EEG signals are **10--100 microvolts** -- about 1,000x smaller than ECG
- A good DIY setup with ADS1299 achieves ~10 uV RMS noise floor
- BioAmp EXG Pill can clearly show **alpha rhythm** (8--12 Hz, eyes closed vs. open)
- Arduino's built-in 10-bit ADC: you'll see blinks and muscle artifacts but not clean brainwaves -- an external ADC (ADS1299, MCP3912) is strongly recommended

### The Five Main Challenges

1. **60Hz Mains Noise**
   - The single biggest enemy of EEG recording
   - Active bias / Drive Right Leg (DRL) circuits help enormously
   - Battery-powered operation is almost mandatory
   - Keep electrode cables short and twisted together

2. **Electrode Contact**
   - Hair is an insulator -- forehead placements (Fp1, Fp2) are easiest
   - Gel electrodes: best signal, disposable, ~$0.50 each
   - Dry electrodes through hair: need spring-loaded "spiky" designs (Ag/AgCl)
   - 3D-printable headsets (like OpenBCI Ultracortex) solve the mechanical problem

3. **Impedance**
   - Must be under 10 kOhm for clean signals
   - Skin prep: light abrasion with NuPrep gel + alcohol wipe
   - Ten20 conductive paste for semi-permanent electrode placement

4. **Motion Artifacts**
   - Muscle tension, jaw clenching, blinks, and head movement create signals 10--100x larger than brain activity
   - Software filtering (notch at 60Hz, bandpass 0.5--45Hz) helps
   - Instruct subjects to sit still with relaxed jaw

5. **Safety**
   - **NEVER connect EEG hardware to mains-powered equipment**
   - Always use battery power (LiPo) or laptop running on battery
   - No galvanic isolation in DIY builds means mains leakage current is a real danger
   - Add current-limiting resistors (e.g., 10 kOhm) on electrode connections
   - The ADS1299 has built-in input protection, but the overall system needs isolation design

### What You Can Realistically Detect with DIY Hardware

| Signal | Frequency | Difficulty | Practical? |
|--------|-----------|-----------|------------|
| Eye blinks (EOG) | DC--4 Hz | Easy | Yes, even with basic hardware |
| Alpha waves (relaxation) | 8--12 Hz | Moderate | Yes, eyes-closed vs. open |
| Beta waves (focus) | 12--30 Hz | Moderate | Yes, with good contact |
| Theta waves (drowsiness) | 4--8 Hz | Moderate | Yes |
| Mu rhythm (motor imagery) | 8--13 Hz | Hard | Possible with multi-channel |
| P300 (event-related potential) | ~300ms latency | Hard | Possible with averaging |
| SSVEP (steady-state visual) | Stimulus freq | Moderate | Yes, popular BCI paradigm |
| Individual thoughts | N/A | Not feasible | No -- this isn't how EEG works |

---

## Hackathon Game Plan

### Fastest From-Scratch Build (Recommended)

**Hardware (~$40--65):**
1. BioAmp EXG Pill ($25--30) -- or order from https://store.upsidedownlabs.tech
2. ESP32 dev board ($10--15) -- any ESP32-WROOM or ESP32-S3 board
3. 3 disposable gel electrodes ($2--3)
4. Electrode cables / snap connectors ($5)
5. Jumper wires ($3)

**Electrode Placement:**
- Active electrode: forehead center (Fpz) or left forehead (Fp1)
- Reference electrode: earlobe (A1 or A2)
- Ground electrode: behind the ear (mastoid) or opposite earlobe

**Firmware (ESP32 Arduino):**
1. Read analog output from BioAmp EXG Pill via `analogRead()`
2. Sample at 256 Hz using a hardware timer
3. Expose a BLE GATT service with a notify characteristic
4. Pack samples into 20-byte BLE packets (10 samples x 16-bit)

**Web Frontend:**
1. Connect to ESP32 via Web Bluetooth API
2. Subscribe to the EEG data characteristic
3. Unpack incoming data into a circular buffer
4. Run FFT via bci.js to extract band powers (delta, theta, alpha, beta)
5. Visualize with Chart.js (real-time line chart + bar chart of band powers)

**Demo Ideas:**
- Alpha wave detector: show real-time alpha power, demonstrate eyes-open vs. eyes-closed difference
- Focus meter: beta/alpha ratio as a "concentration" score
- Blink detector: threshold on EOG artifacts to trigger UI actions
- Meditation timer: track alpha power over a session

### If Budget Allows ($299)

Buy a Cerelog ESP-EEG. Write a Python BrainFlow script to read data and relay via WebSocket. Build a richer multi-channel web visualization. You get 8 channels of research-grade data with proper noise rejection.

---

## Notable GitHub Repos & Resources

### Hardware Projects

| Project | URL | Description |
|---------|-----|-------------|
| Cerelog ESP-EEG | https://github.com/Cerelog-ESP-EEG/ESP-EEG | 8ch ADS1299 + ESP32, WiFi, open source |
| OpenBCI | https://github.com/OpenBCI | Full ecosystem: boards, GUI, headsets |
| BioAmp EXG Pill | https://github.com/upsidedownlabs/BioAmp-EXG-Pill | Cheapest path to EEG |
| Open_EEG-ESP32 | https://github.com/thiagorroque/Open_EEG-ESP32_FW | Wearable BLE EEG firmware |
| AURA BCI | https://github.com/kalpthakkar/AURA-EEG-based-BCI | ESP32+ADS1299+ML |
| EEG-decoding | https://github.com/JamesTev/EEG-decoding | Ultra low-cost MicroPython BCI |
| Ultracortex | https://github.com/OpenBCI/Ultracortex | 3D-printable EEG headset |
| OpenGalea | https://github.com/Caerii/OpenGalea | Open-source mixed-reality BCI |
| neurolabusc open_source_eeg | https://github.com/neurolabusc/open_source_eegecgemg | Arduino+Matlab+Processing |

### Software & Libraries

| Project | URL | Description |
|---------|-----|-------------|
| BrainFlow | https://github.com/brainflow-dev/brainflow | Universal biosensor SDK |
| bci.js | https://github.com/pwstegman/bci.js | Browser-based EEG signal processing + ML |
| muse-js | https://github.com/urish/muse-js | Muse Web Bluetooth library |
| web-muse | https://github.com/itayinbarr/web-muse | Maintained muse-js fork |
| EEGEdu | https://github.com/kylemath/EEGEdu | Browser EEG tutorials (React) |
| MNE-Python | https://github.com/mne-tools/mne-python | Python EEG analysis (research-grade) |
| EEG-ExPy | https://github.com/NeuroTechX/eeg-expy | Python EEG experiments |
| Awesome BCI | https://github.com/NeuroTechX/awesome-bci | Master curated resource list |
| Timeflux | https://timeflux.io | Real-time biosignal processing framework |
| Lab Streaming Layer | https://github.com/sccn/labstreaminglayer | Standard biosignal streaming protocol |

### Crowdfunding / Purchase

| Board | URL |
|-------|-----|
| HackEEG | https://www.crowdsupply.com/starcat/hackeeg |
| FreeEEG32 | https://www.crowdsupply.com/neuroidss/freeeeg32 |
| PiEEG | https://www.crowdsupply.com/hackerbci/pieeg |
| BioAmp EXG Pill | https://store.upsidedownlabs.tech/product/bioamp-exg-pill/ |

---

## Tutorials & Learning Resources

### Step-by-Step Builds
- [Recording EEG with BioAmp EXG Pill + Arduino (Instructables)](https://www.instructables.com/Recording-EEG-From-Pre-Frontal-Cortex-of-Brain-Usi/)
- [Control Arduino LEDs with Your Mind (Hackster)](https://www.hackster.io/upsidedownlabs/controlling-leds-of-arduino-uno-r4-with-your-mind-eeg-d80055)
- [ESP32 EEG Project Logs (Hackaday)](https://hackaday.io/project/178007/logs)
- [3D Printable EEG Cap (Instructables)](https://www.instructables.com/Open-Source-EEG-3D-Printable-Headset-for-Brain-Com/)

### Software / Visualization
- [Building a Real-Time EEG App with Flask and BrainFlow](https://mindgardenai.com/blog/2024-09-27-building-an-advanced-real-time-eeg-analysis-app-with-python-and-brainflow/)
- [BrainFlow Documentation](https://brainflow.readthedocs.io/en/stable/SupportedBoards.html)
- [bci.js Documentation](https://bci.js.org/)
- [Web Bluetooth API (MDN)](https://developer.mozilla.org/en-US/docs/Web/API/Web_Bluetooth_API)

### Community & Further Reading
- [Awesome BCI -- Master Resource List](https://github.com/NeuroTechX/awesome-bci)
- [NeuroTechX -- Global Neurotechnology Community](https://neurotechx.com/)
- [OpenBCI Documentation](https://docs.openbci.com/)
- [DIY Neurotechnology (IEEE Spectrum)](https://spectrum.ieee.org/neurotechnology-diy)

---

*Compiled for the UCSD EEG Hackathon, April 2026.*
