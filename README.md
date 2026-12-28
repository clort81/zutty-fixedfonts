# Zutty - Zero-cost Unicode Teletype

Before coming into serious contact with Zutty (e.g., reporting a bug,
asking for anything), all the below pages are required reading:

[README](https://tomscii.sig7.se/zutty)
[User guide](https://tomscii.sig7.se/zutty/doc/USAGE.html)
[Frequently Asked Questions](https://tomscii.sig7.se/zutty/wiki/FAQ.html)

---

## Message to the Original Zutty Developer (Tom Szilagyi)

This section documents a set of bugs found in `src/font.cc` affecting
PCF (and BDF) bitmap font rendering, explains the underlying font metric
model that was being violated, and describes the corrections applied.

The patched `font.cc` is provided alongside this README. The build system
(`wscript`) and `fontpack.cc` require no changes.

---

### 1. What the Original Code Did Wrong

There were three distinct bugs, all interacting to produce incorrect
glyph placement for fixed-size bitmap fonts.

#### 1.1 Baseline Was Never Set for PCF/BDF Fonts

In `loadFixed()`, the baseline and underline metrics were computed only
inside this branch:

```cpp
if (!overlay && face->height)
{
   double tpy_asc = opts.fontsize *
      (double)face->ascender / face->units_per_EM;
   baseline = trunc (tpy_asc);
   // ... underline metrics ...
}
# Zutty - Zero-cost Unicode Teletype

Before coming into serious contact with Zutty (e.g., reporting a bug,
asking for anything), all the below pages are required reading:

[README](https://tomscii.sig7.se/zutty)
[User guide](https://tomscii.sig7.se/zutty/doc/USAGE.html)
[Frequently Asked Questions](https://tomscii.sig7.se/zutty/wiki/FAQ.html)

---

## Message to the Original Zutty Developer (Tom Szilagyi)

This section documents a set of bugs found in `src/font.cc` affecting
PCF (and BDF) bitmap font rendering, explains the underlying font metric
model that was being violated, and describes the corrections applied.

The patched `font.cc` is provided alongside this README. The build system
(`wscript`) and `fontpack.cc` require no changes.

---

### 1. What the Original Code Did Wrong

There were three distinct bugs, all interacting to produce incorrect
glyph placement for fixed-size bitmap fonts.

#### Baseline Was Never Set for PCF/BDF Fonts

In `loadFixed()`, the baseline and underline metrics were computed only
inside this branch:

```cpp
if (!overlay && face->height)
{
   double tpy_asc = opts.fontsize *
      (double)face->ascender / face->units_per_EM;
   baseline = trunc (tpy_asc);
   // ... underline metrics ...
}
```
That zero baseline is the root cause of the visible misalignment.

#### The second bug was that glyph placement forced glyphs to the top of the character cell.

In the glyph loading routine, the vertical destination offset was computed using the baseline. If the baseline was zero, the code forced the vertical offset to zero. Since PCF fonts always had a zero baseline due to the first bug, every glyph was drawn starting at the top row of the cell, regardless of where it should sit relative to the font baseline.
For glyphs whose ink is near the top of the cell, such as uppercase letters, this could look almost correct. For glyphs with descenders, such as g, j, p, q, and y, the error was obvious. For glyphs positioned high above the baseline, such as apostrophes and quotes, the error was also obvious.

#### The third bug was in the monochrome bitmap blit and clipping arithmetic.
The original monochrome loop mixed source-row skipping with output height. It used a clipped height value as if it were an absolute source row limit. When vertical clipping was required, the loop could skip rows or read beyond the intended region.
The destination row pointer was also calculated from the source row index rather than the output row index. That wrote pixels into the wrong atlas rows when clipping was active.
The bit extraction logic consumed bytes sequentially from the start of each source row, but horizontal source skipping only suppressed writes without correctly compensating bit alignment. If the horizontal skip was not a multiple of eight pixels, the bit alignment drifted.
Background: PCF and BDF Glyph Metrics and Bounding Boxes


### 2.The metric model that a renderer must implement to place PCF and BDF glyphs correctly.

#### Coordinate system
X11 bitmap fonts, with BDF as the human-readable source and PCF as the compiled form, use a coordinate system where the origin is at the baseline, not at the upper-left corner of the character cell.
The X axis increases to the right.
The Y axis increases upward in font coordinate space. This is opposite to normal screen or framebuffer coordinates, where Y usually increases downward.

#### BDF bounding box and advance
Each glyph in a BDF font declares a bounding box and a device width.
The bounding box gives the bitmap width, the bitmap height, the horizontal offset, and the vertical offset.
The device width gives the pen advance. For horizontal text, the important value is the horizontal advance.

### The meaning of the bounding box fields
The width and height are the dimensions of the actual bitmap data in pixels.
The x offset is the horizontal distance from the origin to the left edge of the bitmap. It may be negative if the glyph extends to the left of the origin.
The y offset is the vertical distance from the baseline to the bottom edge of the bitmap. If it is positive, the bottom edge of the bitmap is above the baseline.
The horizontal advance is how far the pen moves after drawing the glyph. In a monospace terminal font this is the character cell width. It is not necessarily the same as the bitmap width. A glyph may be narrower than its cell, or it may overhang the cell.

### Conversion to X11 and PCF metric fields
The BDF fields map to the X11 and PCF metric fields as follows.
The left side bearing equals the bounding box x offset.
The right side bearing equals the bounding box x offset plus the bounding box width.
The character width equals the horizontal advance.
The ascent equals the bounding box y offset plus the bounding box height. This is the top edge of the glyph relative to the baseline.
The descent equals the negative of the bounding box y offset. This represents the bottom edge relative to the baseline.

### Important observations
The descent value is signed. For a glyph that lies completely above the baseline, such as an apostrophe or a quote, the bounding box y offset is positive, so the descent is negative. It must not be clamped to zero.
The bitmap pixel width is the right side bearing minus the left side bearing.
The bitmap pixel height is the ascent plus the descent.
The character width is the advance, not the bitmap width. It is used for cursor movement and cell layout, not for determining how many pixel columns the glyph image contains.
Example: the quoteright glyph
Consider a quoteright glyph whose bounding box is width four, height six, x offset two, y offset twelve, and whose horizontal advance is five.
That gives the following metrics.
The left side bearing is two.
The right side bearing is six.
The character width is five.
The ascent is eighteen, because twelve plus six equals eighteen.
The descent is negative twelve.
The bitmap is four pixels wide and six pixels tall. Its bottom edge sits twelve pixels above the baseline. Its top edge sits eighteen pixels above the baseline.
In screen coordinates, where Y increases downward and the baseline is at baseline-y, the glyph should be drawn at:
destination x equals cell x plus two
destination y equals baseline y minus eighteen

#### Baseline and the top of the terminal cell
For a terminal emulator, the character cell has a fixed height.
The cell height is the font ascent plus the font descent.
The baseline sits font-ascent rows below the top of the cell.
For each glyph, the spacing from the top of the cell to the top of the glyph is the font ascent minus the glyph ascent.
That spacing is not stored as a separate PCF field. It is derived from the global font ascent and the per-glyph ascent.

#### What FreeType provides
When FreeType loads and renders a PCF or BDF glyph, it exposes the glyph placement using the glyph bitmap left and bitmap top values.
The bitmap left value is the left side bearing.
The bitmap top value is the top edge of the glyph above the baseline.
The renderer must supply the baseline. The correct vertical drawing position is the baseline minus the bitmap top.
For scalable fonts, the baseline can be computed from outline metrics. For fixed bitmap fonts, the baseline should be obtained from the selected bitmap strike metrics. In FreeType, the selected size metrics ascender value is expressed in 26.6 fixed-point pixels, so it should be divided by sixty-four to obtain pixels.
This baseline value was missing in the original Zutty code for PCF fonts.

### Changes Made to font.cc
The fixed-size loader now has a fallback for true bitmap fonts.
When the font is not scalable, the baseline is taken from the selected bitmap strike metrics ascender, divided by sixty-four. A robust implementation should use a signed temporary integer for this calculation, clamp the result to the valid cell range, and only then store it in the possibly unsigned baseline member. This avoids compiler warnings about comparing an unsigned value with zero when warnings are treated as errors.
The glyph clipping logic in the glyph loading routine was rewritten.
The new logic computes explicit source skip values and destination offsets.
The horizontal and vertical source skip values describe how many pixels must be skipped from the left and top of the glyph bitmap when the glyph extends outside the cell.
The destination x and y offsets are clamped to the cell dimensions.
The blit width and height are then computed as the overlap between the remaining glyph bitmap and the remaining cell area.
This gives a simple rectangle intersection between the glyph bitmap and the terminal cell.
The monochrome blit loop was corrected.
Instead of consuming bytes sequentially and trying to suppress writes, the corrected loop computes an absolute source x coordinate for every output pixel. It then reads the correct byte from the source row and tests the correct bit using the source x position.
This removes bit drift and correctly handles clipping that does not begin on a byte boundary.
The double-width font constructor should inherit the primary font baseline and underline metrics.
Double-width glyphs must align to the same baseline as the primary font. If a double-width font computed its own baseline independently, it could misalign relative to the normal cell grid. The corrected constructor therefore copies the baseline, underline top, and underline thickness from the primary font.

#### Metric setup for derived fonts should be guarded.
Overlay and double-width fonts should not overwrite inherited baseline and underline metrics. The metric calculation in the fixed-size and scaled loaders should therefore apply only to primary fonts.

#### Wide character routing was widened.
The loadable-character test should treat any glyph whose terminal width is at least two cells as belonging to the double-width font. This includes ordinary double-width East Asian characters, and may also include some Private Use Area glyphs or emoji presentations that report wider-than-normal widths. Zutty does not currently have a separate triple-width font tier, so such glyphs will be clipped to the double-width cell boundary, but they will no longer be dropped accidentally.

#### Atlas offset arithmetic should use size_t.
Atlas byte offsets can become large. Using size_t instead of int avoids overflow on large font atlases.

### Files Modified
src/font.cc contains the fixes described above.
src/fontpack.cc requires no changes.
The wscript build file requires no changes.
Backup files such as font_original.cc, font1.cc, or any other duplicate implementation of the same Font class must be removed from src before building. Waf compiles all C++ source files in the source directory, and duplicate definitions of the same class methods will cause linker errors.
References
FontForge PCF format reference:
https://fontforge.org/docs/techref/pcf-format.html
Adobe BDF Specification, Glyph Bitmap Distribution Format:
https://adobe-type-tools.github.io/font-tech-notes/pdfs/5005.BDF_Spec.pdf
FreeType PCF driver source:
https://github.com/freetype/freetype/blob/master/src/pcf/pcfread.c
X.Org Font Protocol, metric terminology:
https://xorg.freedesktop.org/archive/X11R7.7/doc/fontsproto/fsproto.txt
k****
