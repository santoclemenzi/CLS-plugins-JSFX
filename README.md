# CLS-plugins-JSFX

A small collection of self-contained JSFX plugins for REAPER. The plugins provide two meters, two bus EQs, and two console-style channel strip EQs; the meters pass audio through unchanged.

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

### Bus_Tone_EQ_3Band_HPF

*Formerly `MixbusEQ_3Band_HPF`. REAPER locates JSFX by filename, so existing projects or FX chains that use the old name need the plugin re-added (or the old file kept).*

A stereo mix-bus tone EQ with a high-pass filter. The EQ has a **2 kHz high shelf**, **800 Hz bell**, and **300 Hz low shelf**, each adjustable by ±9 dB. The **HPF** is a 12 dB/octave Butterworth filter adjustable from 20 Hz to 3 kHz. The high-pass filter runs before the three EQ bands.

- **EQ IN** and **HPF IN** switch the EQ and high-pass filter independently.
- Drag a knob vertically to change its value. Hold **Shift** while dragging for finer adjustment; use the mouse wheel for smaller steps; **Ctrl-click** (Windows/Linux) or **Cmd-click** (macOS) to reset a knob (gain to 0 dB, HPF to 20 Hz).
- The JSFX slider order is fixed for controller mappings: HI Gain, MID Gain, LO Gain, HPF Freq, HPF In, EQ In.

### MasterStrip_EQ_3Band

A compact, single-row stereo master bus EQ with a **4 kHz high shelf**, **300 Hz LO/MID bell**, and **90 Hz low shelf**, each adjustable by ±6 dB. It has no filters.

- Knobs run from low to high, left to right. The **IN** box on the left switches the EQ in or out.
- Drag a knob vertically, hold **Shift** for finer adjustment, or use the mouse wheel. **Ctrl/Cmd-click** resets it to 0 dB. A knob's value is shown while the mouse is over it.

### StripEQ_32 and StripEQ_9K

Stereo console-style channel strip EQs: **StripEQ_32** is 32C-style and **StripEQ_9K** is 9000J-style. Both have a vertical panel with four bands (HI, HI MID, LO MID, LO), plus 12 dB/octave high-pass (20 Hz–3.1 kHz) and low-pass (160 Hz–20 kHz) filters. The filters run before the EQ.

| | StripEQ_32 | StripEQ_9K |
|---|---|---|
| HI frequency | 900 Hz–13 kHz | 1.5–22 kHz |
| HI MID frequency | 400 Hz–6 kHz | 600 Hz–7 kHz |
| LO MID frequency | 200 Hz–3.1 kHz | 200 Hz–2.5 kHz |
| LO frequency | 40–600 Hz | 30–450 Hz |
| Gain control range | ±15 dB (HI/LO shelves apply up to ±18 dB) | ±20 dB |
| Mid-band Q | Proportional: narrows as boost or cut increases | Adjustable (0.4–2.5); higher settings also narrow with gain |

- HI and LO are shelves by default; **BELL** switches either to a bell.
- **EQ IN** and **FILTERS IN** switch the four bands and the two filters independently. Filters are off by default.
- **E** (StripEQ_9K only) selects softer HI and LO shelf curves.
- Drag a knob vertically, hold **Shift** for finer adjustment, or use the mouse wheel. **Ctrl/Cmd-click** resets it to its default.
- Slider numbers 1–14 match between the two strip EQs, so they can share controller mappings. StripEQ_9K adds HI MID Q, LO MID Q, and E as sliders 15–17.

## Install in REAPER

1. In REAPER, choose **Options → Show REAPER resource path in explorer/finder**.
2. Copy the `.jsfx` files into the `Effects` folder in that resource directory (or a subfolder within it).
3. Re-scan the FX browser, or restart REAPER. Find the plugins by their filenames or descriptions in the FX browser and insert them on a track.

## Show a plugin's embedded UI in the TCP or MCP

Each plugin has a custom JSFX `@gfx` interface. After inserting a plugin, open the track's FX chain, right-click the plugin in the FX list, and enable **Show embedded UI in TCP** to display it in the Track Control Panel, or **Show embedded UI in MCP** to display it in the Mixer Control Panel. Enable both if you want it in both places. Resize the track or mixer strip as needed to give the UI room; opening the FX window remains an alternative.

`BusInput_PeakRMS_TCP` and `MasterStrip_EQ_3Band` opt to remove the embedded-UI frame in REAPER 7.45 and later. This affects their appearance only, not metering or audio.
