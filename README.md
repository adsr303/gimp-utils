## GIMP Script-Fu Utilities (AdSR fork)

### Purpose

This repository is a fork that updates `adsr-split-toning.scm` to work with GIMP 3.0 and keeps a small collection of Script-Fu utilities originally authored by AdSR.

### Scripts

- **adsr-split-toning.scm**: Split-toning effect based on a tutorial, with additional options. Updated for GIMP 3 (Script-Fu v3).
- **adsr-highpass-sharpen.scm**: High-pass sharpening overlay based on multiple tutorials. Adjustable and non-destructive. (Legacy: written for GIMP 2.x)
- **adsr-bw-films.scm**: Simulates light response of various black-and-white films via channel mixer presets. (Legacy: written for GIMP 2.x)

### Requirements

- GIMP 3.0+ for `adsr-split-toning.scm`
- GIMP 2.10.x for legacy scripts, unless migrated (see status below)

### Installation

1. Copy the `.scm` files into your GIMP user scripts directory.
   - Windows: `C:\Users\<you>\AppData\Roaming\GIMP\3.0\scripts\`
   - macOS: `~/Library/Application Support/GIMP/3.0/scripts/`
   - Linux: `~/.config/GIMP/3.0/scripts/`
2. Refresh scripts in GIMP (Filters → Refresh Scripts) or restart GIMP.

### Usage (Menu Paths)

- Split-Toning: `Filters → Artistic → Split-Toning...`
- High-Pass Sharpen: `Filters → Enhance → High-Pass Sharpen...`
- Black-and-White Film: `Colors → Black-and-White Film`

### GIMP 3 Migration Status

- `adsr-split-toning.scm`: migrated to Script-Fu v3 (GIMP 3 compatible)
- `adsr-highpass-sharpen.scm`: legacy Script-Fu (GIMP 2.x API)
- `adsr-bw-films.scm`: legacy Script-Fu (GIMP 2.x API)

### Contributing

Issues and pull requests are welcome, especially around migrating legacy scripts to GIMP 3 / Script-Fu v3 and improving documentation. Please keep changes focused and include brief before/after screenshots where relevant.

### Development notes

- Headless smoke test example (adjust IDs to your environment):
```bash
gimp-3.0 -idf --batch "(adsr-split-toning 1 (vector 2) '(255 198 0) 75 '(43 198 255) FALSE)" --batch "(gimp-quit 0)"
```
- Windows (PowerShell) example:
```powershell
& "C:\Program Files\GIMP 3.0\bin\gimp-3.0.exe" -idf --batch "(adsr-split-toning 1 (vector 2) '(255 198 0) 75 '(43 198 255) FALSE)" --batch "(gimp-quit 0)"
```
- Windows (CMD) example:
```bat
"C:\Program Files\GIMP 3.0\bin\gimp-3.0.exe" -idf --batch "(adsr-split-toning 1 (vector 2) '(255 198 0) 75 '(43 198 255) FALSE)" --batch "(gimp-quit 0)"
```
- macOS/Linux example:
```bash
gimp-3.0 -idf --batch '(adsr-split-toning 1 (vector 2) '(255 198 0) 75 '(43 198 255) FALSE)' --batch '(gimp-quit 0)'
```
- Tip: To obtain image/layer IDs for batch, temporarily run interactively and query via PDB browser or write a small Script-Fu to print `(car (gimp-image-list))` and `(gimp-image-get-selected-layers ...)`.

### License

Original scripts were authored by AdSR (see headers in each `.scm` file). This fork does not change licensing terms; please verify or add a `LICENSE` file appropriate for redistribution.

### Credits

- Original author: AdSR
- Maintainers of this fork: contributors listed in Git history
