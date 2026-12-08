# Audio Lens Seekbar

A seekbar component for [foobar2000](https://www.foobar2000.org) that shows the whole track as a picture you
can click — a spectrogram, waveform, live spectrum or loudness map — with standards-compliant measurements on
top.

Windows and macOS · Default UI and Columns UI · 64 and 32 bit · no external tools (no ffmpeg), no scripting · free

**[Download the latest version](../../releases/latest)** · [Changelog](CHANGELOG.md) · [foobar2000 component page](https://www.foobar2000.org/components/view/foo_audiolens)

![Audio Lens Seekbar in foobar2000](screenshots/01-hero.png)\
*Waveform lens as the main seekbar, spectrogram lens with level scale below — two independent panels.*

## Requirements

- foobar2000 2.0 or newer, 64-bit or 32-bit, on Windows 10 or 11
- or foobar2000 for Mac 2.x on macOS 12 or newer (Apple silicon and Intel)

## Installation

1. Download `foo_audiolens-<version>.fb2k-component` from the [releases](../../releases/latest).
2. Double-click it, or use *Preferences → Components → Install…*, and restart foobar2000.
3. Add the panel:
   - **Default UI:** *View → Layout → Enable layout editing*, right-click an area, *Add New UI Element →
     Visualisation → Audio Lens Seekbar*.
   - **Columns UI:** *Preferences → Columns UI → Layout*, add *Audio Lens Seekbar* (category
     *Visualisations*); it can also be used as a toolbar.

**macOS:** the same file contains the Mac version (since 1.4.0). In foobar2000 for Mac, go to *Preferences →
Components*, click *+*, choose the file and restart foobar2000. Then *View → Layout → Edit Layout* and add a line
`audiolens` where the panel should go; `audiolens id=<name>` gives a panel settings of its own (panels with the same
id share them). Settings: right-click → *Configure this panel…* or *Preferences → Display → Audio Lens Seekbar*.

![Audio Lens Seekbar in foobar2000 for Mac](screenshots/15-macos.png)\
*foobar2000 for Mac: spectrogram with the peak, true peak and PSR curves.*

## Lenses

![The four lenses](screenshots/02-lenses.png)\
*The same track in all four lenses: spectrogram with metric curves, waveform, live spectrum bars at the playback
position, loudness heatmap.*

| Lens | Shows |
|---|---|
| Spectrogram | Frequency content over time, linear or logarithmic, mix / left / right / side / stereo (mirrored or stacked), FFT 1024–16384, guide lines at your own frequencies |
| Waveform | Peak and RMS envelope, plain or three frequency bands; stereo, mix, left, right or side (signed, mirrored or half-wave); short samples and deep zoom as a line like in a wave editor |
| Spectrum bars | Bar spectrum at the playback position, also live for streams: stereo layouts, octave and third-octave bands, A/C weighting, peaks, LED segments, waveform or progress bar timeline |
| Loudness heatmap | Short-term and momentary loudness (EBU R128) |

![Stereo spectrogram and spectrum bars](screenshots/13-new-modes.png)\
*Stereo spectrogram (left channel above, right below), stereo spectrum bars with LED segments, octave bands and
256 bars, both A-weighted.*

## Streams: live view and timeshift

Internet radio, tracks of unknown length and excluded file types show the last 30 s to 10 min in every lens,
scrolling as you listen (*Right-click → Display → Live window (streams)*): title changes as dotted lines, a time axis
relative to now or as clock time, the values in the corner since the stream started. Optionally an oscilloscope mode
and a curtain (no joke) over the part that is still empty.

![Live view of an internet radio stream](screenshots/14-stream.png)\
*An internet radio stream shortly after the start: stereo spectrogram of the last 30 seconds, the station and the
current title at the top left, the curtain still covering the part that is yet to come.*

With **timeshift**, Audio Lens keeps the stream in memory. Pause it and continue later, or click into the live view
to hear a passage again. *End* or a click at the right edge returns to live. Start a stream with *Playlist →
Audio Lens → Play with timeshift*, or turn it on for all radio streams under *Preferences → Audio Lens Seekbar →
Analysis*.

## Measurements

![Clipping markers and loudness curves](screenshots/04-clipping.png)\
*Clipping markers along the top, true peak above 0 dBTP, a local dynamic range around 4 dB.*

- **Curves** (up to four): local dynamic range, crest factor, PSR, PLR, sample peak (total, left, right), true
  peak, RMS left/right, momentary and short-term loudness, stereo width, phase correlation, L/R balance,
  brightness (spectral centroid).
- **Values** in the corner: DR (TT DR Offline Meter algorithm, track and per channel), integrated loudness,
  loudness range, max. momentary / short-term loudness, sample and true peak, RMS, PLR, crest factor,
  ReplayGain, correlation, width, balance, bandwidth.
- Clipping and true-peak markers, phase correlation strip.

### Accuracy

Loudness, loudness range and true peak are checked against the EBU Loudness Test Set (EBU Tech 3341 and 3342)
and the compliance material of ITU-R BS.2217 (mono up to 22.2 channels): all 122 checks pass within the
tolerances of the standards, typically within 0.03 LU. The track DR matches foo_dr_meter.

### Multichannel

![Dolby Atmos track](screenshots/07-multichannel.png)\
*A Dolby Atmos (TrueHD) track: loudness and true peak over all 8 channels, the waveform shows a stereo
downmix.*

Loudness follows ITU-R BS.1770 over all channels (surround channels weighted, LFE excluded); 5.1, 7.1, Dolby
Atmos channel beds and more. The display shows a stereo downmix.

## Quality report (optional)

![Quality report](screenshots/06-quality-report.png)\
*A 96 kHz / 24 bit file that is neither: nothing above 20 kHz and only 16 bits in use.*

Detects upsampled or resampled files, a possible lossy source (adjustable sensitivity), fake bit depth,
clipping, DC offset, inter-sample peaks and mono compatibility problems. Off by default; when enabled, a small
badge appears only if something is found.

## Compare versions

Audio Lens Compare shows up to six versions of a song — original, remaster, vinyl, hi-res — in a window of their
own: select 2–6 tracks in a playlist and choose *Audio Lens → Compare*.

![Audio Lens Compare](screenshots/11-compare.png)\
*Five versions of the same song: lanes with spectrograms (top) and the overlay with short-term loudness and the
spectrum difference to the reference at equal loudness (bottom).*

- The versions are aligned automatically, even with different pauses or speed (vinyl, PAL), and share one
  timeline and marker. Click a lane or press 1–6 to continue in another version at the same spot (A/B).
- *Lanes* show each version in a lens of its own; *Overlay* draws the short-term loudness of all versions and
  their average third-octave spectrum — or its difference to a reference version, optionally at equal loudness,
  which shows the EQ of each mastering.
- A table lists LUFS-I, LRA, DR, true peak, PLR, bandwidth, alignment and quality findings.
- Export a comparison sheet as PNG or to the clipboard.

## Zoom, export and more

![Zoomed view](screenshots/05-zoom.png)\
*Ctrl + wheel zooms into the timeline; the visible section is analyzed again in finer detail.*

![Analysis sheet](screenshots/03-analysis-sheet.png)\
*An exported analysis sheet with cover, spectrogram, curves, waveform and measurements.*

- Every panel has its own settings and name; 21 built-in presets (analysis, spectrum bars, style, retro) plus
  your own; *View → Audio Lens: Next / Previous preset* switches them by key.
- 24 color themes, including C64, Amstrad CPC, NES, Sega Master System, Amiga (Workbench, Copper-Bar), LCARS,
  Lagoon, Amber and an adaptive theme from the album art; own colors for waveform, bars and background.
- Position marker to your taste: width down to a crisp 1 px line, color, outline, optional glow — or hidden.
- Playback highlight: the played or the upcoming part of the lens darker, curves fading away from the marker.
- Transparent background: the panel can show your layout's or skin's background, with adjustable lens opacity.
- Control bar at the top edge of the panel (appears when the mouse gets there): lens, theme and preset at one click,
  a die for a random preset, menus for everything else.
- Fullscreen across one or more monitors, optionally as an analysis sheet with cover, measurements and a running
  marker; the mouse buttons Back / Forward switch tracks there.
- Export the view or an analysis sheet as PNG or to the clipboard, also for spectrum bars.
- Playlist context menu *Audio Lens → Analyze (add to cache) / Remove from cache*; optionally analyzes the next
  track during playback. Results are kept in a memory and a compressed disk cache; panels showing the same
  track share one analysis. File types that are slow to decode (e.g. DST, video) can be excluded,
  also by double extension (e.g. `*.dst.iso`) or codec (`codec:dst`); they fill their picture while they play. Tag editors and ReplayGain scanners can write to a file while it is
  being analyzed; *Right-click → Pause analysis* holds all analyses.

![Retro themes](screenshots/09-themes.png)\
*Some of the themes: C64, NES, Sega Master System, Amstrad CPC (spectrum bars), green monitor.*

## Usage

| Action | Effect |
|---|---|
| Click / drag | Seek (when stopped: start playback there; streams with timeshift: listen from there) |
| Mouse wheel, Left / Right | Seek −/+ 5 s (step and direction: *Display → Mouse wheel and arrow keys*; arrow keys after a click on the panel) |
| Ctrl + wheel | Zoom at the mouse position |
| Shift + wheel, horizontal wheel, Ctrl + drag | Pan |
| Home | Reset zoom |
| Middle click | Fullscreen on/off (Esc or F11 to leave); can be set to play / pause or nothing |
| Mouse at the top edge | Control bar |
| Back / Forward mouse buttons | In fullscreen: previous / next track |
| Right click | Menu: lens, metrics, appearance, display, zoom, presets, configure, export, fullscreen |
| Own keys | *View → Audio Lens: Next / Previous preset* (assign under *Preferences → Keyboard Shortcuts*) |

Panel settings: right-click → *Configure this panel…*. Defaults for new panels, all visible panels and global
options (cache, fullscreen, pre-analysis, analysis by file type, compare): *Preferences → Visualisations →
Audio Lens Seekbar*.

![Preferences](screenshots/12-preferences.png)\
*Preferences: main page and metrics; appearance and spectrogram; spectrum bars and waveform.*

## Feedback

Bug reports and suggestions are welcome — in the [issues](../../issues) or in the hydrogenaudio forum thread.

## License

Copyright (c) 2026 Stefan Eireiner. All rights reserved. The component is free of charge; the unmodified package may
be passed on. See [LICENSE.txt](LICENSE.txt). This repository contains documentation and releases only; the
source code is not published.

Third-party software used by the component — the foobar2000 SDK, pfc and libPPUI, the Columns UI SDK, WTL and
PFFFT — is listed with its licenses in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
