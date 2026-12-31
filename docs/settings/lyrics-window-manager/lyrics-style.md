# Lyrics Style

Configure the typography, layout, and visual styling of the lyrics text.

## Typography & Layout

- <AppIcon name="TextAlignCenter" /> **Alignment**: Set the alignment of the lyrics block. For horizontal lyrics: Left, Center, Right or Alternating (Left/Right). For vertical lyrics: Top, Center, Bottom or Alternating (Top/Bottom). Enable **Preserve Original Alignment** to use the alignment specified in the lyrics content (TTML only), which disables manual alignment.
- <AppIcon name="TextDirectionRotate90" /> **Lyrics Content Layout**: Choose whether lyrics text flows **Horizontal** (standard) or **Vertical** (traditional Asian top-to-bottom style). Expand it to find the **Lyrics Layout Sequence** drag-and-drop list, which reorders how lyric layers stack (e.g. Original, Translation, Transliteration).
- <AppIcon name="TextWrap" /> **Auto Wrap**: Automatically wrap long lyric lines to the next line to prevent them from extending beyond the window edges.
- <AppIcon name="LayoutRowFour" /> **Layout mode**: Choose how lyric lines are arranged:
  - **Continuous scrolling**: Lyrics scroll freely; use **Current Line Position** (1-99%, default 50%) to move the vertical focal point of the currently playing line (e.g. 50% centers it, a lower value pushes it toward the top).
  - **Fixed line count**: Lyrics are arranged in a fixed number of rows (requires Auto Wrap to be off). Configure **Visible lines** (1-10; used when the lyrics only contain the original text, the font size adapts to the count), **Rows with translation or transliteration** (1-10; used when the current lyrics contain an enabled translation or transliteration) and **Current line row** (the 1-based row the current line occupies).
- <AppIcon name="TextLineSpacing" /> **Line Spacing**:
  - **Overall Line Spacing**: Adjusts the vertical gap between separate lyric lines (0-2x, default 0.5x).
  - **Inner Line Spacing**: Adjusts the gap between the Original text, Translation, and Transliteration within the *same* line (-0.1x to 2x, default 0.1x).

## Font Settings

- <AppIcon name="TextFont" /> **Font Family**: Independently select fonts for **CJK Unified Ideographs** (Chinese/Japanese/Korean) and **Latin Characters**.
- <AppIcon name="TextBold" /> **Font Weight**: Choose from Thin (100) all the way up to Extra Black (900).
- <AppIcon name="CalligraphyPen" /> **Lyrics Stroke Width**: Add an outline to the text (0-10px) to make it pop against complex backgrounds.
- <AppIcon name="TextFontSize" /> **Font Size**:
  - In **Continuous scrolling** mode, enable **Auto Adjust** for dynamic sizing, or manually set fixed font sizes (12-256) independently for Transliteration, Original, and Translation.
  - In **Fixed line count** mode, the font size adapts to the row count; use **Translation size ratio** (20-100%, default 70%) and **Transliteration size ratio** (20-100%, default 55%) to scale the auxiliary tracks.

## Color & Opacity

- <AppIcon name="TextColor" /> **Font Color**: BetterLyrics provides intelligent color extraction — **Adapt to Lyrics Background (Colored)**, **Adapt to Lyrics Background (Grayed)** — or a **Custom** color for 5 different states:
  - Stroke (Played): Outline of sung text
  - Stroke (Unplayed): Outline of unsung text
  - Non-current Line: Background lyrics
  - Current Line (Played): Currently sung active text
  - Current Line (Unplayed): Currently unsung active text
- <AppIcon name="CircleHalfFill" /> **Font Opacity**: Fine-tune the transparency levels (0-100%) for:
  - Transliteration (default 60%)
  - Original (Played) (default 100%)
  - Original (Unplayed) (default 30% for a faded look)
  - Translation (default 60%)

## Lyrics Card Style
- **Style**: Select a preset visual style for lyrics share cards (Lyrics Card).
