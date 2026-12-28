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