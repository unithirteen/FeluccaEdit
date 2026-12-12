# Audio-reactive HOME artwork

The HOME oscilloscope has been replaced by the supplied animated cat GIF. The waveform trace is no longer drawn. The same artwork is used in MENU > LARGE's compact HOME graph strip, scaled to fit.

The GIF is stored as 16 compact 4-bit frames in `firmware/src/boykisser_frames.h`. Its background, dark linework, and red details are mapped to the active UI palette at draw time. New or uninitialized devices default to the light PAPER palette. Existing saved palette choices are preserved; choose COLOR > PAPER on an already-configured device to switch it to the light theme.

Animation speed follows the recent output audio peak. Silence holds the first frame, quieter audio advances slowly, and louder audio advances more quickly. The speed is capped to avoid wasting display time on excessive redraws.

The audio-reactive artwork changes the HOME display only. The synthesis/audio path is not changed. No hardware firmware build or flashable package is produced by this source-only revision.