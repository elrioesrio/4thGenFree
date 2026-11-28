# 4thGenFree

**Free, open-source, read-only OBD-II diagnostics for 4th-generation Ram trucks:**
- Ram 1500, 2009–2018
- Ram 2500/3500 HD, 2010–2018
- Ram 1500 Classic, 2019–2024

Supported engines are the 3.7L V6, 4.7L V8, 3.6L Pentastar, 5.7L HEMI, 6.4L HEMI, 3.0L EcoDiesel and 6.7L Cummins.

> ⚠️ **Read before use.** 4thGenFree is provided **"as is", without warranty, and at your own risk**.
> It's for information only and isn't a substitute for the official service manual or a qualified technician.
> **Never use it while driving.** See [DISCLAIMER.md](DISCLAIMER.md).

> 4thGenFree is an independent project. It is **not affiliated with or endorsed by Stellantis, FCA US, Ram, Mopar,
> or Cummins**. See [TRADEMARKS.md](TRADEMARKS.md).

---

## Download & run
Download the release zip, extract it, and double-click **4thGenFree.exe**. You don't need to install anything.

Each time it opens, the app shows the **liability waiver**. Tick the box and click **I Agree** to continue;
**Decline** closes the app.

> **Windows SmartScreen:** the .exe isn't code-signed, so Windows may say "Windows protected your PC".
> Click **More info → Run anyway**. If you'd rather not, run it from source (below) so you can read every line first.

### Run from source
```
pip install pyserial
python ram_diag.py
```
To rebuild the exe:
```
pip install pyinstaller
python icon.py 4thGenFree.ico
pyinstaller --onefile --windowed --name 4thGenFree --icon 4thGenFree.ico ram_diag.py
```

## Connect
1. Plug an **ELM327-compatible adapter** (USB, or Bluetooth paired in Windows) into the OBD-II port under the dash.
2. Turn the key to RUN, or start the engine.
3. The app finds the adapter automatically, remembers it, and reconnects if the connection drops.

Bluetooth LE-only adapters (no COM port) aren't supported.

## Features
| Page | What it does |
|---|---|
| Dashboard | Connection status, vehicle details (from the VIN, editable), live gauges, fuel trims and trend charts |
| Trouble Codes | Codes from the engine and transmission computers, engine-specific possible causes, service-manual-style steps, freeze frame, clear codes (with confirmation), and an Owner's manual search |
| Live Data | Every supported sensor, with min/max, a chart and CSV recording |
| Health Report | A 0–100 score and findings, with suggested checks |
| Maintenance & Upgrades | Owner's-manual-type specs, service schedule, and reliability, towing and comfort suggestions |
| Truck Settings | Read-only module and calibration info, plus a checklist of factory service functions to perform with a dealer-level tool |
| Privacy & Data | General information on connected services, official ways to manage them, and your data rights |

## What 4thGenFree does **not** do
- It doesn't write, change, or unlock vehicle module settings, calibrations or software. The only thing it can
  change is the standard "clear codes" request, after a confirmation.
- It doesn't provide instructions to disable, bypass, remove or modify emissions equipment, safety systems,
  telematics equipment, or tracking devices.
- It doesn't include engine tunes, performance or emissions-related modifications, or lighting or safety-reminder
  overrides.
- It doesn't contain manufacturer software, calibration files, security algorithms, or service-manual text. The
  manual-style steps and specs are written independently; always confirm them in the official manual.
- It doesn't collect or send any data. See [PRIVACY.md](PRIVACY.md).

---

## Legal

| Document | What it covers |
|---|---|
| [LICENSE](LICENSE) | **MIT License**: free to use, copy, modify and share. Provided "as is" with no warranty or liability |
| [DISCLAIMER.md](DISCLAIMER.md) | Terms of use, safety, assumption of risk, limitation of liability, indemnification |
| [PRIVACY.md](PRIVACY.md) | No data collection; what's stored locally |
| [TRADEMARKS.md](TRADEMARKS.md) | Trademark notices and non-affiliation |
| [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) | Licenses for bundled open-source software (Python, Tcl/Tk, pySerial, PyInstaller) |

**When you redistribute** the app or source, keep `LICENSE`, `DISCLAIMER.md`, `PRIVACY.md`, `TRADEMARKS.md` and
`THIRD_PARTY_NOTICES.md` with it. Modified versions must not be presented as the original project.

**Summary:**
- **Free, as is, at your own risk.**
- The authors aren't liable for any damage, injury, fines, or other loss from using it.
- You're responsible for following all laws, including emissions and safety laws.
- Not affiliated with any vehicle manufacturer.

*These documents are general templates, not legal advice. If you distribute the Software widely, have them
reviewed by a lawyer licensed in your jurisdiction.*

Copyright © 2026 The 4thGenFree Author(s). Released under the MIT License.

