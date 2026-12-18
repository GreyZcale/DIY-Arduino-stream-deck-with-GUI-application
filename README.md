<img width="1907" height="1027" alt="Screenshot 2026-12-18 153642" src="https://github.com/user-attachments/assets/0f3424ec-3fea-484a-9e02-0cb8e5f5e70c" />
<img width="1917" height="1036" alt="Screenshot 2026-12-18 153733" src="https://github.com/user-attachments/assets/33ce150e-f485-4e11-94c8-1c456f92277e" />
<img width="1907" height="996" alt="Screenshot 2026-12-18 153710" src="https://github.com/user-attachments/assets/1a9e550b-9768-48dd-8707-ad84fea73d62" />
<img width="2880" height="2160" alt="IMG_8039" src="https://github.com/user-attachments/assets/c3e6f080-146a-4c22-bfc4-8df6c2d2ef2c" />
Arduino Stream Deck Studio

A customizable Windows desktop GUI and background controller for an Arduino Nano–based Stream Deck with physical buttons and rotary potentiometers.

Built in Python with Tkinter Canvas hardware UI, automatic Arduino Nano COM port detection, per-app Windows audio mixing, and native Windows System Tray background execution.

Credit: Grey

Hardware Schematic

Preview unavailable

Component	Arduino Nano Pin	Default Signal / Function
Potentiometer 1 (10kΩ)	A0 (outer pins to 5V & GND)	V0_<0..1023> → Master Volume
Potentiometer 2 (10kΩ)	A1 (outer pins to 5V & GND)	V1_<0..1023> → Discord Volume
Potentiometer 3 (10kΩ)	A2 (outer pins to 5V & GND)	V2_<0..1023> → Spotify Volume
Push Buttons SW1–SW8	D2–D9 (INPUT_PULLUP to GND)	SPOTIFY, MODRINTH, DISCORD, PREV, NEXT, PAUSE, SCREENSHOT, MUTE

(Digital button pins D2–D9 reflect standard INPUT_PULLUP active-LOW wiring and can be matched to whichever pins your .ino sketch uses.)

Custom PCB Layout

Preview unavailable

Visual Layout: pcb_layout.svg (4×2 Cherry MX switches at 19.05 mm pitch + 3× 9 mm potentiometers + bottom-mounted Arduino Nano V3 on a 90 × 90 mm 2-layer board)
KiCad PCB File: pcb/stream_deck.kicad_pcb (open in KiCad, assign/adjust any custom button pins to match your .ino, add a GND copper pour, and run DRC before exporting Gerbers)
Features
Automatic Arduino Nano Detection & Hot-Plug Reconnect
Automatically scans and scores USB-Serial adapters—including CH340 / CH341 / CH9102 (1A86:7523), FTDI FT232R (0403:6001), Silicon Labs CP210x (10C4:EA60), Prolific PL2303, RP2040, ESP32, and Official Arduino Nano / Every / 33 boards—plus a Windows Registry fallback (HARDWARE\DEVICEMAP\SERIALCOMM).
Automatically ignores Bluetooth virtual serial ports and legacy motherboard COM1 ports.
Reconnects automatically if the USB cable is unplugged and replugged, even if Windows assigns a new COM port number.
Interactive Stream Deck UI (Deck Keys)
Rounded glass keycaps with 14 built-in vector icons, custom glow colors, hover states, and green/red execution flash animations.
Remap any hardware signal to:
Launch Application (.exe / .lnk / .bat browser, optional CLI arguments, and one-click installed-app picker)
Open File / Folder / URL
Media / System Key (playpause, prevtrack, nexttrack, stop, volumemute, volumeup, volumedown, etc.)
Keyboard Hotkey (includes a built-in key combination recorder)
Toggle Audio Mute (Master Output, Microphone Input, or a specific running app)
Run Shell Command
Capture Next learns any physical button signal straight from your Arduino Nano.
Rotary Potentiometer Audio Mixer (Rotary Knobs)
Interactive 270° circular dials that update live with incoming knob readings and can be dragged or mousewheel-scrolled to test controls directly in the GUI.
Assign any knob (V0, V1, V2, or custom tags) to:
Master Volume (Direct Windows Mixer) — smooth 0%–100% control (auto-unmutes when raised)
Master Volume (Media Keys) — step-based volumeup / volumedown key emulation
Application Volume — per-app Windows mixer control across all audio sessions of a running process (e.g. discord, spotify, chrome, obs64)
Active Window App Volume — dynamically adjusts the volume of whichever application window is currently focused
Microphone Input Volume
Per-knob Deadzone (%) jitter filter, Invert Direction, 0% / 100% Endpoint Snapping, and Capture Next Knob learning.
Background Mode & Windows System Tray
Closing the window (X) or clicking Run in Bg minimizes the app to the Windows System Tray while keeping serial listening active in the background.
Single-instance guard (127.0.0.1:47832) prevents two instances from conflicting over the COM port—relaunching brings the running window back up.
Optional Start with Windows toggle launches the app silently in the background on login.
Live Serial Monitor & Hardware Simulator (Ports & Monitor)
Inspect detected COM ports, USB VID:PID, scores, and live RX byte counts (Last RX & RX: N B).
Inject simulated serial signals (e.g. PAUSE, V0_512) to test mappings without hardware connected.
Import, export, or reset JSON configuration profiles (stream_deck_config.json).
Serial Protocol (Arduino → PC)

The software listens over USB-Serial (default 9600 baud, UTF-8, newline- or carriage-return-delimited):

Input Type	Format	Example	Behavior
Button Press	<SIGNAL>\n	SPOTIFY, PAUSE, MUTE	Triggers the mapped button action (case-insensitive)
Potentiometer / Knob	<TAG>_<0..1023>\n	V0_512, V1_1023, V2_0	Scales 0..1023 to 0%–100% and adjusts the mapped audio target
Default Mappings
Signal / Tag	Default Action / Target
SPOTIFY	Launch Spotify
MODRINTH	Launch Modrinth App
DISCORD	Launch Discord (Update.exe --processStart Discord.exe)
PREV	Media Key: prevtrack
NEXT	Media Key: nexttrack
PAUSE	Media Key: playpause
SCREENSHOT	Hotkey: win+printscreen
MUTE	Hotkey: ctrl+shift+m
V0_<val>	Master Volume (Direct Mixer)
V1_<val>	Discord Application Volume
V2_<val>	Spotify Application Volume

All mappings, applications, icons, colors, and signal names can be customized live inside the GUI and are saved automatically to stream_deck_config.json.

Requirements
OS: Windows 10 / Windows 11
Python: Python 3.10+ (with built-in tkinter)
Python Packages:
pyserial
pycaw
PyAutoGUI
psutil
comtypes

Install dependencies with:

powershell
pip install pyserial pycaw PyAutoGUI psutil comtypes
Quick Start
Close Arduino IDE Serial Monitor (or any older script using the Arduino's COM port).
Run the application using any of the following:
Double-click Launch Stream Deck.bat to open the Studio GUI.
Double-click Start in Background.bat to start directly in the Windows System Tray.
Or run via terminal:
powershell
python main.py
Command-Line Flags
Flag	Description
--background / --tray / --minimized	Start hidden in the Windows System Tray
--quit	Gracefully stop an already-running background instance
Project Structure
text
gui2/
├── main.py                   # Entry point, DPI awareness, CLI flags, single-instance guard
├── app_gui.py                # Main Studio GUI (Deck Keys, Rotary Knobs, Ports & Monitor)
├── ui_widgets.py             # Custom Canvas widgets (rounded keycaps, rotary dials, vector icons)
├── arduino_detector.py       # USB VID/PID scoring & Windows Registry COM port discovery
├── serial_worker.py          # Background serial reader, chunked RX parser, hot-plug reconnect
├── audio_actions.py          # Windows Core Audio (pycaw) & keyboard/app action execution
├── config_manager.py         # Atomic JSON config persistence & installed-app auto-discovery
├── tray_background.py        # Pure-ctypes 64-bit Win32 System Tray, wakeup socket, Startup toggle
├── test_stream_deck.py       # Unit & Tkinter GUI smoke tests
├── schematic.svg             # Hardware wiring schematic (Arduino Nano + 8 keys + 3 pots)
├── pcb_layout.svg            # 2D Top/Bottom custom PCB visual layout (90 x 90 mm)
├── pcb/
│   └── stream_deck.kicad_pcb # KiCad PCB file (needs KiCad DRC check before Gerber export)
├── Launch Stream Deck.bat    # Windows GUI launcher
├── Start in Background.bat   # Windows background tray launcher
└── README.md
Running Tests
powershell
python -m unittest discover -p "test_*.py" -v
Troubleshooting
Arduino Nano doesn't appear or won't connect
Ensure you have the USB-to-Serial driver installed for your board (e.g., CH340/CH341 driver for clones with VID:PID 1A86:7523, or FTDI drivers for FT232R boards).
Verify your USB cable supports data (not charge-only).
Access is denied on COM port
Close Arduino IDE's Serial Monitor, Cura, or any standalone Python serial script holding the port, then click Connect or Scan Ports.
Connected, but RX: 0 B stays at 0
Check that the Baud dropdown matches your Arduino sketch (Serial.begin(9600) by default, or 115200).
Confirm your Arduino sketch is uploaded and printing lines via Serial.println(...).
App launch button shows Path not found
Select the keycap in Deck Keys and click Browse .exe... or Pick Installed App ▾, then click Save Key.
Credits
Grey — Creator & Project Credit
