<img width="1907" height="1027" alt="Screenshot 2026-12-18 153642" src="https://github.com/user-attachments/assets/0f3424ec-3fea-484a-9e02-0cb8e5f5e70c" />
<img width="1917" height="1036" alt="Screenshot 2026-12-18 153733" src="https://github.com/user-attachments/assets/33ce150e-f485-4e11-94c8-1c456f92277e" />
<img width="1907" height="996" alt="Screenshot 2026-12-18 153710" src="https://github.com/user-attachments/assets/1a9e550b-9768-48dd-8707-ad84fea73d62" />
<img width="2880" height="2160" alt="IMG_8039" src="https://github.com/user-attachments/assets/4c758ef5-2f25-4b0e-abfd-c4fd12d6d0a9" />

Arduino Stream Deck Studio

A customizable Windows desktop GUI and background controller for an Arduino Nano–based Stream Deck with physical buttons and rotary potentiometers.

Built in Python with Tkinter Canvas hardware UI, automatic Arduino Nano COM port detection, per-app Windows audio mixing, and native Windows System Tray background execution.

Credit: Grey

Hardware Schematic

Component	Arduino Nano Pin	Default Signal / Function
Potentiometer 1 (10kΩ)	A0 (outer pins to 5V & GND)	V0_<0..1023> → Master Volume
Potentiometer 2 (10kΩ)	A1 (outer pins to 5V & GND)	V1_<0..1023> → Discord Volume
Potentiometer 3 (10kΩ)	A2 (outer pins to 5V & GND)	V2_<0..1023> → Spotify Volume
Push Buttons SW1–SW8	D2–D9 (INPUT_PULLUP to GND)	SPOTIFY, MODRINTH, DISCORD, PREV, NEXT, PAUSE, SCREENSHOT, MUTE

(Digital button pins D2–D9 reflect standard INPUT_PULLUP active-LOW wiring and can be matched to whichever pins your .ino sketch uses.)

Custom PCB Layout

Visual Layout: IMG_8XXX.png (4x2 Cherry MX switches at 19.05 mm pitch + 3x 9 mm potentiometers + bottom-mounted Arduino Nano V3 on a 90 x 90 mm 2-layer board)
KiCad PCB File: stream_deck_kicad.pcb (open in KiCad, assign/adjust any custom button pins to match your .ino, add a GND copper pour, and run DRC before exporting Gerbers)
Features
Automatic Nano Detection & Hot-Plug Reconnect

Automatically scans and scores USB-serial adapters — including CH340 / CH341 / CH9102 (1A86:7523), FTDI FT232R (0403:6001), Silicon Labs CP210x (10C4:EA60), Prolific PL2303, RP2040, ESP32, and Official Arduino Nano / Every / 33 boards — plus a Windows Registry fallback (HARDWARE\DEVICEMAP\SERIALCOMM). Automatically ignores Bluetooth virtual serial ports and legacy motherboard COM1 ports. Reconnects automatically if the USB cable is unplugged and replugged, even if Windows assigns a new COM port number.

Interactive Stream Deck UI (Deck Keys)

Rounded glass keycaps with 14 built-in vector icons, custom glow colors, hover states, and green/red execution flash animations. Remap any hardware signal to:

Launch Application (.exe / .lnk / .bat browse, optional CLI arguments, and one-click installed app picker)
Open File / Folder / URL
Media / System Key (playpause, prevtrack, nexttrack, stop, volumemute, volumeup, volumedown, etc.)
Keyboard Hotkey (includes a built-in key combination recorder)
Toggle Audio Mute (Master Output, Microphone Input, or a specific running app)
Run Shell Command

Capture Next learns any physical button signal straight from your Arduino Nano.

Rotary Potentiometer Audio Mixer (Rotary Knobs)

Interactive 270° circular dials that update live with incoming knob readings and can be dragged or mousewheel-scrolled to test controls directly in the GUI. Assign any knob (V0, V1, V2, or custom tags) to:

Master Volume (Direct Windows Mixer) — smooth 0%–100% control (auto-mutes when zeroed)
Master Volume (Media Keys) — step-based volume up / volume down key emulation
Application Volume — per-app Windows mixer control across all audio sessions of a running process (e.g. discord, spotify, chrome, obs64)
Active Window App Volume — dynamically adjusts the volume of whichever application window is currently focused
Microphone Input Volume

Per-knob Deadzone (%) jitter filter, Invert Direction, 0% / 100% Endpoint Snapping, and Capture Next Knob learning.

Background Mode & Windows System Tray

Closing the window (X) or clicking Run in Tray minimizes the app to the Windows system tray while keeping serial listening active in the background. Single-instance guard (127.0.0.1:47652) prevents two instances from conflicting over the COM port — relaunching brings the running window back up. Optional Start with Windows toggle launches the app silently in the background on login.

Live Serial Monitor & Hardware Simulator
Monitor/inspect detected COM ports, USB VID:PID, scores, and live RX byte counts (last RX & RX/s).
Inject simulated serial signals (e.g. PAUSE, V0_512) to test mappings without hardware connected.
Import, export, or reset JSON configuration profiles (stream_deck_config.json).
Serial Protocol (Arduino → PC)

The software listens over USB-Serial (default 9600 baud, UTF-8, newline- or carriage-return-delimited):

Input Type	Format	Example	Behavior
Button Press	<signal>	SPOTIFY, PAUSE, MUTE	Triggers the mapped button action (case-insensitive)
Potentiometer / Knob	<TAG>_<0-1023>	V0_512, V1_1023, V2_0	Scales 0–1023 to 0%–100% and adjusts the mapped audio target
Default Mappings
Signal / Tag	Default Action / Target
SPOTIFY	Launch Spotify
<CHECK_ROW_2>	(blurry in screenshot — check default mapping in stream deck studio.py)
DISCORD	Launch Discord (check exact parenthetical note from your original text)
PREV	Media Key: prevtrack
NEXT	Media Key: nexttrack
PAUSE	Media Key: playpause
SCREENSHOT	Hotkey: win+printscreen
MUTE	Hotkey: ctrl+shift+m
V0	Master Volume (Direct Mixer)
V1_Discord	Application Volume
V2_Spotify	Application Volume

All mappings, applications, icons, colors, and signal names can be customized live inside the GUI and are saved automatically to stream_deck_config.json.

Quick checks before committing
Replace IMG_8XXX.png with the exact .png filename in your repo root (the digits are too blurry in the screenshot to read safely).
Fill in <CHECK_ROW_2> (between SPOTIFY and DISCORD), the DISCORD note, and any alternate knob format if there was one after <TAG>_<0-1023> or (that text was unreadable/stripped in the screenshot).
Check that the last line (...saved automatically to stream_deck_config.json.) doesn't duplicate whatever comes after to in the part scrolled below your viewport, then click GitHub's Preview tab before committing.
bno gimme a text
markdown
Custom PCB Layout
KiCad PCB File: stream_deck_kicad.pcb (open in KiCad, assign/adjust any custom button pins to match your .ino, add a GND copper pour, and run DRC before exporting Gerbers)
Layout: 4x2 Cherry MX switches at 19.05 mm pitch + 3x 9 mm potentiometers + bottom-mounted Arduino Nano V3 on a 90 x 90 mm 2-layer board
Features
Automatic Nano Detection & Hot-Plug Reconnect

Automatically scans and scores USB-serial adapters — including CH340 / CH341 / CH9102 (1A86:7523), FTDI FT232R (0403:6001), Silicon Labs CP210x (10C4:EA60), Prolific PL203/PL2303, RP2040, ESP32, and Official Arduino Nano / Every / 33 boards — plus a Windows Registry fallback (HARDWARE\DEVICEMAP\SERIALCOMM). Automatically ignores Bluetooth virtual serial ports and legacy motherboard COM1 ports. Reconnects automatically if the USB cable is unplugged and replugged, even if Windows assigns a new COM port number.

Interactive Stream Deck UI (Deck Keys)

Rounded glass keycaps with 14 built-in vector icons, custom glow colors, hover states, and green/red execution flash animations. Remap any hardware signal to:

Launch Application (.exe / .lnk / .bat browse, optional CLI arguments, and one-click installed app picker)
Open File / Folder / URL
Media / System Key (playpause, prevtrack, nexttrack, stop, volumemute, volumeup, volumedown, etc.)
Keyboard Hotkey (includes a built-in key combination recorder)
Toggle Audio Mute (Master Output, Microphone Input, or a specific running app)
Run Shell Command

Capture Next learns any physical button signal straight from your Arduino Nano.

Rotary Potentiometer Audio Mixer (Rotary Knobs)

Interactive 270° circular dials that update live with incoming knob readings and can be dragged or mousewheel-scrolled to test controls directly in the GUI. Assign any knob (V0, V1, V2, or custom tags) to:

Master Volume (Direct Windows Mixer) — smooth 0%–100% control (auto-mutes when zeroed)
Master Volume (Media Keys) — step-based volume up / volume down key emulation
Application Volume — per-app Windows mixer control across all audio sessions of a running process (e.g. discord, spotify, chrome, obs64)
Active Window App Volume — dynamically adjusts the volume of whichever application window is currently focused
Microphone Input Volume

Per-knob Deadzone (%) jitter filter, Invert Direction, 0% / 100% Endpoint Snapping, and Capture Next Knob learning.

Background Mode & Windows System Tray

Closing the window (X) or clicking Run in Tray minimizes the app to the Windows system tray while keeping serial listening active in the background. Single-instance guard (127.0.0.1:47652) prevents two instances from conflicting over the COM port — relaunching brings the running window back up. Optional Start with Windows toggle launches the app silently in the background on login.

Live Serial Monitor & Hardware Simulator
Monitor/inspect detected COM ports, USB VID:PID, scores, and live RX byte counts (last RX & RX/s).
Inject simulated serial signals (e.g. PAUSE, V0_512) to test mappings without hardware connected.
Import, export, or reset JSON configuration profiles (stream_deck_config.json).
Serial Protocol (Arduino → PC)

The software listens over USB-Serial (default 9600 baud, UTF-8, newline- or carriage-return-delimited):

Input Type	Format	Example	Behavior
Button Press	<signal>	SPOTIFY, PAUSE, MUTE	Triggers the mapped button action (case-insensitive)
Potentiometer / Knob	<TAG>_<0-1023>	V0_512, V1_1023, V2_0	Scales 0–1023 to 0%–100% and adjusts the mapped audio target
Default Mappings
Signal / Tag	Default Action / Target
SPOTIFY	Launch Spotify
DISCORD	Launch Discord
PREV	Media Key: prevtrack
NEXT	Media Key: nexttrack
PAUSE	Media Key: playpause
SCREENSHOT	Hotkey: win+printscreen
MUTE	Hotkey: ctrl+shift+m
V0	Master Volume (Direct Mixer)
V1_Discord	Application Volume
V2_Spotify	Application Volume

All mappings, applications, icons, colors, and signal names can be customized live inside the GUI and are saved automatically to stream_deck_config.jso
