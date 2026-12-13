<div align="center">

# Pilot Tablet

### Your whole flight bag in one tablet, in the cockpit or on your iPad.

A free electronic flight bag (EFB) plugin for X-Plane 12: moving map, charts, flight planning,
weather, checklists and logbook, inside the sim and on any phone or tablet.

[![Download](https://img.shields.io/github/v/release/flysimdev/PilotTabletXP?label=Download&style=for-the-badge&color=3b82f6)](https://github.com/flysimdev/PilotTabletXP/releases/latest)
[![X-Plane 12](https://img.shields.io/badge/X--Plane-12.1%2B-1f2937?style=for-the-badge)](https://www.x-plane.com)
[![Platforms](https://img.shields.io/badge/Windows%20%7C%20macOS%20%7C%20Linux-1f2937?style=for-the-badge)](#compatibility)
[![Free](https://img.shields.io/badge/price-free-16a34a?style=for-the-badge)](#support)

![Pilot Tablet moving map](Interface.png)

</div>

## Why Pilot Tablet?

A typical X-Plane flight means a flight-planning website, a chart website, a PDF of the approach plate, a
METAR site, a checklist on paper and a notepad for the clearance, and you alt-tab out of the
cockpit to reach any of them.

Pilot Tablet puts all of that into one app, the way real pilots fly with an iPad. Open it as a
tablet window **inside X-Plane** with one key or yoke button, or connect your **real iPad, Android
tablet or phone** over Wi-Fi. Use both at once: every screen shares the same plan, notes and
checklist.

## Features

- 🗺️ **Moving map**: airports, VOR/NDB, waypoints, airways and airspaces with floor and ceiling,
  your route with top of climb/descent, trend vector, range rings and a ruler. Dark, light,
  street, terrain and satellite maps.
- 🛬 **Live airport diagrams** built from your installed scenery, with your aircraft taxiing on them.
- 🧭 **Flight planning**: SID, STAR and approach from X-Plane's navdata (Navigraph too), route
  strings with airways, and a live navlog with wind-corrected headings, fuel and ETAs.
- 📋 **Send to X-Plane** loads the plan into the default FMS, GNS or G1000, with `.fms` export
  for add-on FMCs like the Zibo 737.
- 📑 **Charts**: FAA plates for every US airport (no account), worldwide official charts with a free
  ChartFox account, plus your own PDFs and aircraft manuals. **Place any chart on the moving map.**
- 🌦️ **Weather**: X-Plane and real-world METAR/TAF, decoded, plus winds and temperatures aloft.
- ⚖️ **Performance**: weights vs MTOW, set fuel and payload in the sim, fuel planner, crosswind,
  density altitude, descent and other calculators.
- ✅ **Checklists** for the C172, A320 family, 737NG and generic GA and jets, picked for your
  aircraft. Check the next item with a **keyboard key or a joystick/yoke button**, even while the
  tablet is hidden.
- 📝 **Notes**: clearance and ATIS templates, a scratchpad and a sketch pad for finger or Apple Pencil.
- 📒 **Automatic logbook**: block and air times, landing rate and G with a rating, CSV export.
- 🎛️ **Aircraft controls**: radios, transponder, pushback, ground services, time of day,
  reposition to any runway or gate.
- 🖥️ **In-sim, pop-out or VR**: move and resize the tablet, pop it out to a second monitor, or use
  it in VR.
- 🌙 **Dark, light and red night mode**, and an **IFR / VFR** switch that hides what a VFR flight
  doesn't need.

![Checklists](Checklist.png)

## Get flying in a minute

1. **Download** the latest zip from [Releases](https://github.com/flysimdev/PilotTabletXP/releases/latest).
2. **Copy the `PilotTabletXP` folder** into `X-Plane 12/Resources/plugins/`.
3. **Start X-Plane** and open **Plugins › FSD Pilot Tablet › Show / hide tablet**.
4. In the tablet, go to **Settings › Hotkeys** and give **Show / hide tablet** a key or a joystick button.

On your iPad or phone: **Plugins › FSD Pilot Tablet › Show connection window (QR code)** and
scan the code. The **[User Guide](https://flysimdev.github.io/PilotTabletXP/)** explains everything else,
with screenshots of every page. It is also in the download, and on each release, as a
[PDF](https://github.com/flysimdev/PilotTabletXP/releases/latest/download/PilotTablet-User-Guide.pdf).

## Compatibility

| | |
|---|---|
| **Simulator** | X-Plane 12.1 or newer |
| **Windows 10/11** | Everything, including the tablet window inside X-Plane and in VR |
| **macOS** (Intel and Apple Silicon) | On any phone, tablet or browser (the in-sim window is Windows only for now) |
| **Linux** | On any phone, tablet or browser (the in-sim window is Windows only for now) |
| **Devices** | iPad, Android tablets, phones, any modern browser on your network |
| **Controls** | Keyboard keys, joystick and yoke buttons, X-Plane commands |
| **Aircraft** | Any. Checklists are picked automatically for common types |
| **Navdata** | X-Plane's default data, or Navigraph if installed in `Custom Data` |

## FAQ

**Does it work with add-on aircraft?**
Yes. The map, charts, weather, checklists and logbook work with any aircraft. *Send to X-Plane*
loads the default FMS, GNS and G1000; for add-on FMCs, use *Save .fms* and load the plan in the FMC.

**Why is the download so big?**
The in-sim tablet on Windows brings its own Chromium engine (about 370 MB). It runs as a small
separate program: if it ever crashes, X-Plane keeps running and the tablet restarts on its own.

**Do I need an internet connection?**
Only for online charts, real-world weather and the online map styles. Navdata, airport
diagrams, planning, checklists and the logbook all work offline.

**Will updating delete my plans, logbook or charts?**
No. Your data lives in `X-Plane 12/Output/PilotTablet`, outside the plugin folder.

**Is it safe to use on my network?**
Anyone on your home network can open the tablet. To allow only the X-Plane PC, set
`"bind": "127.0.0.1"` in `PilotTabletXP/config.json`.

## Support

Pilot Tablet is free. If it makes your flying easier, a donation helps FlySimDev keep building
tools for flight simmers:

[![Donate with PayPal](https://img.shields.io/badge/Donate-PayPal-00457C?style=for-the-badge&logo=paypal&logoColor=white)](https://www.paypal.com/donate/?hosted_button_id=KHUJKNM8PXR7E)
[![More by FlySimDev](https://img.shields.io/badge/More%20by-FlySimDev-3b82f6?style=for-the-badge&logo=github&logoColor=white)](https://github.com/flysimdev)

Found a bug or have an idea? [Open an issue](https://github.com/flysimdev/PilotTabletXP/issues).

<sub>For flight simulation use only. Not for real-world navigation. Map data © OpenStreetMap
contributors, Esri, OpenTopoMap.</sub>
