# Changelog

## 1.4.1

- **Fullscreen crash fixed:** A middle click while a menu was open in fullscreen could crash foobar2000.
- **Mouse wheel back to the previous track:** In fullscreen, turning the wheel back within the first 2 s of a track goes to the previous track.
- **Clearer cache settings:** Memory cache and disk cache each have their own row with size, *Clear* and current usage. Before, a selector made it look as if you had to choose one of them. *Preferences → Audio Lens Seekbar → Analysis*
- **Timeshift with External Tags:** Radio streams wrapped with *Wrap for External Tags* (e.g. for station logos) now also play with timeshift, and their tags stay.
- **Play with timeshift** is now always in the playlist menu for radio streams, also when timeshift is on for all streams.

## 1.4.0

- **macOS:** Audio Lens Seekbar is now also available for the Mac version of foobar2000 (macOS 12 or newer, Apple silicon and Intel) with the same features: all lenses, metrics, preferences, Compare, export, fullscreen, live view and timeshift. In the layout editor, add a line `audiolens` at the position where it fits for your layout.
- **Live view for streams:** internet radio, tracks of unknown length and excluded file types can now show the last 30 s
  to 10 min in every lens, scrolling as you listen. Title changes appear as dotted lines, the time axis counts back
  from now or shows the clock time, and values in the corner cover everything since the stream started.
  Optional: oscilloscope mode (the picture wraps around) and a curtain over the part that is still empty.
  *Right-click → Display → Live window (streams)*
- **Timeshift for internet radio:** pause a stream and continue where you left off, or click into the live view to
  hear a passage again. *End* or a click at the right edge returns to live. *Playlist → Audio Lens → Play with
  timeshift*, or for all radio streams: *Preferences → Audio Lens Seekbar → Analysis*.
- **Excluded file types** (e.g. DST) fill their picture while they play.
- **Control bar:** move the mouse to the top edge of the panel. It holds lens, theme and preset with previous / random
  / next, a die for a randomly generated preset, and menus for metrics, display, zoom, export, fullscreen and
  settings. *Display → Show control bar at the top edge*
- **Fullscreen as analysis sheet:** cover, title and file info, the lens, a waveform and the measurements, like an
  exported sheet but with a running marker. *Right-click → Fullscreen as analysis sheet*
- **Mouse buttons Back / Forward** in fullscreen: previous / next track.
- **Export image for spectrum bars:** the bars at the marker with frequency and level axes, the waveform of the
  whole track and the measurements.
- **Analysis by codec:** the list of excluded file types also takes codecs, e.g. `codec:dst` for DST-compressed
  SACD images next to uncompressed DSD with the same extension. *Preferences → Audio Lens Seekbar → Analysis*
- **Compare:** the lanes are labeled with the title instead of the folder; equal labels get a distinguishing
  addition (folder, file name).
- Labels at the marker, guide line labels and title changes no longer overlap.

## 1.3.4

- **Tags can be written during analysis:** Tag editors, ReplayGain and true peak scanners no longer fail on a file that is currently being analyzed. The analysis steps aside and continues where it left off.
- **Pause analysis:** Holds all analyses, e.g. while a scanner is running. Cached results are still shown. *Right-click → Pause analysis (all panels)*.
- **Bandwidth of hi-res files** is measured correctly when the highs fade out gently or the recording has noise up to the top. Before, such files could show about 20–25 kHz and a false "Likely upsampled".

## 1.3.3

- **Preferences fixed at >100 % scaling:** The pages were cut off on the right. They now use the same font as foobar2000 and fit at any scaling.
- **Double extensions** in the analysis list, e.g. `dst.iso` or `dst.dff`: exclude only files which were renamed that way (such as DST-compressed SACD images) instead of all ISO or DFF files. *Preferences → Audio Lens Seekbar → Analysis*
- **Mouse wheel:** seek step of 1, 2, 5, 10 or 30 s and reversed direction.
  *Right-click → Display → Mouse wheel and arrow keys*
- **Arrow keys:** after a click on the panel, Left / Right seek by the same step.

## 1.3.2

- **Short samples:** as soon as the waveform is resolved (short samples such as a single kick, or deep zoom), it is
  drawn as a connected line like in a wave editor instead of an envelope; stereo as two lanes (L above, R below).
  Whole tracks look as before.
- **Switch presets by key:** *View → Audio Lens: Next preset / Previous preset* steps the last used panel through the
  built-in presets, then your own; assign keys under *Preferences → Keyboard Shortcuts*. The panel briefly shows
  the preset category and name.
- **New built-in presets:** Clipping Check, Sample View, Fading Peaks, LCARS Console, Amber Glow, Amiga Workbench
  and Amiga Copper-Bar. *Right-click → Presets → Built-in*
- New color themes **Amiga Workbench** and **Amiga Copper-Bar**. *Right-click → Appearance → Color theme*
- **When stopped:** the panel shows the last played track, the focused playlist entry or nothing.
  *Right-click → Display → When stopped, show*
- **Guide line labels** can be turned off, separately for the spectrogram and the spectrum bars.
  *Guide lines → Show labels*
- **Compare:** the third-octave spectra of versions with different sample rates (e.g. 44.1 and 96 kHz) now agree in
  the bass; before, they could differ by up to 5 dB.

## 1.3.1

- **Bandwidth fixed:** tracks whose high frequencies fall off gradually (no lowpass) showed far too low a
  bandwidth, sometimes below 10 kHz – a lossy copy of the same track could show more than the lossless original.
  Lossy files at high sample rates counted encoder residue above the lowpass (AAC at 96 kHz: 34.4 instead of
  19.6 kHz).
- **Bandwidth explained:** for lossy files the readout names the encoder lowpass (*BW 19.6 kHz (encoder lowpass)*).
  In Compare the bandwidth column shows the loss against the reference in red, e.g. *19.6 kHz (−16.9) lowpass*.
- **Quality report:** a DC offset below −40 dBFS is now a note (blue) instead of a warning – inaudible and harmless.
  Lossy files no longer report *Upsampled* or *Resampled from 44.1 kHz*: their cutoff is the encoder's lowpass.
- New color theme **Amber** (night blue to amber). *Right-click → Appearance → Color theme*

## 1.3.0

- **Spectrum bars, much extended:** *Right-click → Lens → Spectrum bars options*
  - Live for streams, tracks of unknown length and excluded file types; optionally also for normal playback
    (*Use live audio while playing*).
  - Layouts: bottom-up, mirrored, stereo L top / R bottom, stereo L | R with the bass in the center or outside.
  - Frequency and level range, number of bars (auto, 16–256), octave and third-octave bands with standard center
    frequencies, A- or C-weighting (levels in dB(A) / dB(C)).
  - Response (fast, normal, smooth), peaks (classic, gravity, fade out), LED segments.
  - Timeline below the bars: waveform, progress bar or none; seeking only there.
  - Tooltip with band and level, optionally updating live.
  - Own preferences page: *Preferences → Audio Lens Seekbar → Spectrum bars*
- **Channel in every lens:** the waveform can show stereo, mix, left, right or side; single channels as signed,
  mirrored or half-wave. *Right-click → Lens → Waveform options*
- **Stereo spectrogram:** mirrored at 0 Hz (as before) or stacked with 0 Hz at the bottom of each half.
  *Right-click → Lens → Spectrogram options → Layout*
- **Guide lines:** your own frequencies (up to 8) and a common style (dotted, dashed, solid; width, color,
  opacity); also shown in Spectrum bars. *Spectrogram options → Guide lines*
- **Colors:** new color themes LCARS and Lagoon; own colors for waveform, spectrum bars and background; a theme
  for tracks without a cover in *Album art*; *Ensure contrast* keeps everything readable on any background.
  *Right-click → Appearance*
- **New built-in presets,** grouped as Analysis, Spectrum bars, Style and Retro: RTA (1/3 octave), Stereo Bars,
  Loudness Bars (A-weighted), Hi-Res Check, Stereo Image. *Right-click → Presets → Built-in*
- **Menus and preferences reorganized:** the context menu follows the preferences pages (*Appearance*: colors,
  playback position, transparency; *Display*: title, labels, behavior). Frequency labels, level scale and the new
  *Show channel labels (L/R)* now apply to all lenses. New preferences page *Appearance*; cache and pre-analysis
  moved to *Analysis*.
- The position marker can be drawn behind title, labels and values. *Appearance → Playback position → Marker →
  Behind text*

## 1.2.0

- **Audio Lens Compare:** compare up to six versions of a song (e.g. original, remaster, vinyl, hi-res) in a window
  of their own. Select 2–6 tracks in a playlist and choose *Audio Lens → Compare* (or *View → Audio Lens
  Compare*).
  - The versions are aligned automatically, even with different pauses or speed (vinyl, PAL). All lanes share
    one timeline and marker; click a lane or press 1–6 to continue in another version at the same spot (A/B).
  - *Overlay* view: short-term loudness of all versions, the average third-octave spectrum or its difference to
    a reference version, optionally at equal loudness.
  - Any version can be the reference: alignment and the spectrum difference are measured against it. Click
    the circle in the *Ref* column to switch.
  - Table with LUFS-I, LRA, DR, true peak, PLR, bandwidth, alignment and quality findings; versions can be
    hidden.
  - Export a comparison sheet as PNG or to the clipboard.
  - Labels, default view and reference rule: *Preferences → Audio Lens Seekbar → Compare*.
- **Playback highlight:** lens and curves (default), lens reversed (the upcoming part is darker), curves only or
  off. Replaces *Shade played portion*. *Right-click → Display → Playback position → Highlight*
- The position marker can be hidden. *Right-click → Display → Playback position → Marker → Show marker*
- Waveform: L/R labels and the center line can be hidden. *Right-click → Lens → Waveform options*
- Freely adjustable level range (upper and lower limit). *Right-click → Lens → Spectrogram options → Level range
  → Custom…*
- Values and curve labels optionally without units. *Preferences → Audio Lens Seekbar → Metrics*
- Middle click: fullscreen (default), play / pause or nothing. *Right-click → Display → Middle click*
- Analysis by file type: all files, all except a list, or only a list — e.g. to skip slow-to-decode DST or
  video files; excluded tracks still work as a seekbar. *Preferences → Audio Lens Seekbar → Analysis*
- The adaptive album art theme follows the brightness of the cover: dark covers no longer give bright colors.
- Faster and sharper lens when zooming, panning and resizing.
- Smoother position marker on high refresh rate monitors, and less drawing load.
- *Follow playback* no longer moves a zoomed view while paused.

## 1.1.0

- **Position marker** can be configured: width (down to a crisp 1 px line), color (white, theme color or your
  own), dark outline, smooth or whole-pixel movement. *Right-click → Display → Position marker*
- **Transparent background:** the panel can show the background of your layout or skin; the opacity of the lens
  is adjustable. *Right-click → Display → Transparent background*
- Darkening of the played part can be switched off. *Right-click → Display → Shade played portion*
- Loudness values are labelled LUFS-I, LUFS-M and LUFS-S.
- About 40 % smaller disk cache, and the new format is designed to stay valid in future versions. Cache files from
  1.0 are not reused: each track is analyzed once more.
- Several panels showing the same track (e.g. spectrogram and waveform) now share one analysis.
- Fixed: in Default UI layout editing mode, right-click shows the layout menu again (e.g. *Replace UI Element*).
- Fixed: the quality report badge shows its details even when tooltips are off; findings are also written to the
  console.
- Fixed: the loudness heatmap no longer repeats values that are already shown in the corner.

## 1.0.0 — first release

- Lenses: spectrogram, waveform (plain / 3-band), spectrum bars at the playback position, loudness heatmap;
  the lens can be switched off.
- Metrics: up to four curves out of 16 (dynamics, level, loudness, stereo, spectrum) and 17 values, clipping /
  true-peak markers, phase correlation strip.
- Loudness, LRA and true peak per ITU-R BS.1770 / EBU R128, verified with the EBU Loudness Test Set and
  ITU-R BS.2217 (122/122 checks); multichannel files measured over all channels.
- DR per the TT DR Offline Meter algorithm (matches foo_dr_meter).
- Optional quality report: upsampling, lossy source, fake bit depth, clipping, DC offset, inter-sample peaks,
  mono compatibility.
- Per-panel settings and names, 9 built-in presets plus user presets, 19 color themes.
- Zoom and pan with finer re-analysis, multi-monitor fullscreen, image and analysis-sheet export.
- Playlist menu: analyze into the cache / remove from the cache; optional pre-analysis of the next track;
  memory and compressed disk cache.
- Default UI and Columns UI (panel and toolbar), 64 and 32 bit.
