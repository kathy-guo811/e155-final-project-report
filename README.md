# Multisensor Polygraph — E155 Final Project

Quarto website for the E155 (Microprocessor-Based Systems) final project at Harvey Mudd College by Ishita Raje and Kathy Guo.

## Pages
- `index.qmd`: abstract, system block diagram, photos, acknowledgements
- `documentation.qmd`: schematic, new hardware, references, bill of materials
- `fpga.qmd`: FPGA design and testbenches
- `mcu.qmd`: MCU design
- `results.qmd`: specs and how each one was verified, with scope captures
- `about.qmd`: team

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
