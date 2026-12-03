# breakouts

## 0.8.3

### Patch Changes

- 56990e6: `$margin-properties`, `$padding-properties` and `$padding-space-scale` in `base/spacing` are now private: they were never documented or configurable. The spacing classes are unchanged (#12).
- ae66cbb: Themes now emit the spacing and position utilities too, so a theme loaded on its own gives the same layers as the full bundle (#10).

## 0.8.2

### Patch Changes

- d343b33: The README is rewritten from the source: every class, custom property, variable and default is checked against the code, with the grid's measured widths, the entry points, the full colour token and utility lists, themes and their limits, and customisation at build time and at runtime. The demo site is rebuilt as a Breakouts grid at work, with live widths, a class picker at any width and the full reference. No change to the CSS.
