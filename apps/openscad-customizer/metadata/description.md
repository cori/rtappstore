# OpenSCAD Customizer

A self-hosted browser-based OpenSCAD customizer. It loads models from public GitHub repositories, converts the OpenSCAD customizer annotations into a form, renders the result with OpenSCAD compiled to WebAssembly, and exports the generated model.

## First run

1. Open the app.
2. Paste a GitHub repository or direct `.scad` link, for example:
   - `https://github.com/OWNER/REPO`
   - `https://github.com/OWNER/REPO/blob/main/path/model.scad`
3. Pick a model, adjust its parameters, render it, and download the result.

## Notes

- Public GitHub repositories only. Private repositories are not supported without additional proxy/auth work.
- Rendering happens in the browser; the app does not need a backend render service.
- The source is GPL-2.0-or-later. This package is built from [cori/openscad-customizer](https://github.com/cori/openscad-customizer), a Docker packaging fork of [NickLD/openscad-customizer](https://github.com/NickLD/openscad-customizer).
