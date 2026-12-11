# Multisensor Polygraph — E155 Final Project

Quarto website for the E155 (Microprocessor-Based Systems) final project at Harvey Mudd College by Ishita Raje and Kathy Guo.

## Pages
- `index.qmd`: abstract, specifications, system overview, photos
- `design.qmd`: schematic, FPGA design, MCU design, new hardware
- `results.qmd`: spec results table, oscilloscope captures, full-session plot
- `documentation.qmd`: source code link, bill of materials, references
- `team.qmd`: team bios and acknowledgements

Images are in `images/`.

## Build
```
quarto preview      # live preview
quarto render       # builds the site into _site/
```

## Publish to GitHub Pages
```
quarto publish gh-pages
```
