# CLS-plugins-JSFX

A small collection of self-contained JSFX plugins for REAPER. The plugins provide two meters and a mix-bus EQ; the meters pass audio through unchanged.

## Included plugins

### BusInput_PeakRMS_TCP

A compact stereo input peak and RMS meter, intended to be placed **first in a bus FX chain** so it reads the signal entering the bus. It does not alter audio.

- **PK** shows the currently falling sample-peak reading; **RMS** shows average stereo RMS over the selected window; **MAX** holds the highest sample peak since reset.
- Click the meter to reset MAX. If the panel is too narrow to show MAX, a red mark indicates that the maximum reached 0 dBFS.
- **RMS window** sets the averaging time (50–1000 ms); **Peak fall** sets how quickly PK falls; **RMS +3 dB (AES-17)** applies the AES-17 RMS calibration offset.

### MasterStrip_K14_Correlation

A stereo master/bus meter combining a K-14-style loudness meter and a phase-correlation display. It passes audio through unchanged.

- The K-14 meter shows the integrated left/right level relative to the -14 dBFS reference. Its peak lamp lights when either input reaches -1 dBFS; the maximum K reading is also held.
- The correlation display shows the current stereo phase correlation and its recent range. Values near +1 indicate similar/in-phase channels; values below 0 indicate potential mono-compatibility problems.
- Click anywhere on the meter to reset the maximum K reading and peak lamp.
- **Layout** puts either the K-14 meter or correlation display on top. **K-14 needle** selects the louder channel, L/R power average, or separate L/R needles. **AES-17 +3 dB** applies RMS calibration. **K-14 integration time**, **Correlation response**, and **Correlation range hold** adjust the respective meter timings.

### MixbusEQ_3Band_HPF

A stereo mix-bus tone EQ with a high-pass filter. The EQ has a **2 kHz high shelf**, **800 Hz bell**, and **300 Hz low shelf**, each adjustable by ±9 dB. The **HPF** is a 12 dB/octave Butterworth filter adjustable from 20 Hz to 3 kHz. The high-pass filter runs before the three EQ bands.

- **EQ IN** and **HPF IN** switch the EQ and high-pass filter independently.
- Drag a knob vertically to change its value. Hold **Shift** while dragging for finer adjustment; use the mouse wheel for smaller steps; **Ctrl-click** (Windows/Linux) or **Cmd-click** (macOS) to reset a knob (gain to 0 dB, HPF to 20 Hz).
- The JSFX slider order is fixed for controller mappings: HI Gain, MID Gain, LO Gain, HPF Freq, HPF In, EQ In.

## Install in REAPER

1. In REAPER, choose **Options → Show REAPER resource path in explorer/finder**.
2. Copy the `.jsfx` files into the `Effects` folder in that resource directory (or a subfolder within it).
3. Re-scan the FX browser, or restart REAPER. Find the plugins by their filenames or descriptions in the FX browser and insert them on a track.

## Show a plugin's embedded UI in the TCP or MCP

Each plugin has a custom JSFX `@gfx` interface. After inserting a plugin, open the track's FX chain, right-click the plugin in the FX list, and enable **Show embedded UI in TCP** to display it in the Track Control Panel, or **Show embedded UI in MCP** to display it in the Mixer Control Panel. Enable both if you want it in both places. Resize the track or mixer strip as needed to give the UI room; opening the FX window remains an alternative.

`BusInput_PeakRMS_TCP` opts to remove the embedded-UI frame in REAPER 7.45 and later. This affects its appearance only, not metering or audio.
