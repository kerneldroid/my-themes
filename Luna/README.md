# Luna

Luna is a colorscheme family designed specifically for the NvChad (Neovim) base46 theme manager to balance readability and contrast.

## Design Philosophy

Luna uses controlled micro-deviations in the OKLCH color space to optimize code reading:
- **Contrast Optimization:** Retains structured lightness and chroma boundaries to eliminate glare and halo-effects while avoiding flat uniformity.
- **Accented Readability:** Yellow is darkened to prevent retina strain, while blue color intensity is boosted to ensure readability.
- **Micro-deviations:** Introduces 1–4% lightness shifts to create distinct visual anchors for faster syntax parsing.

## Theme Configuration

To activate a theme, place the desired file under `lua/themes/` and specify the filename (without `.lua`) in your NvChad `chadrc.lua`:
```lua
M.base46 = {
  theme = "obsidian_vitreous", -- options: obsidian_vitreous, arctic_moss, sienna_earth, alabaster_ink, sage_mist, oasis_sand
}
```

## Code & File Structure

The NvChad base46 theme configurations are located in [lua/themes/](lua/themes/):
- [obsidian_vitreous.lua](lua/themes/obsidian_vitreous.lua) (Dark Obsidian)
- [arctic_moss.lua](lua/themes/arctic_moss.lua) (Dark Arctic)
- [sienna_earth.lua](lua/themes/sienna_earth.lua) (Dark Sienna)
- [alabaster_ink.lua](lua/themes/alabaster_ink.lua) (Light Alabaster)
- [sage_mist.lua](lua/themes/sage_mist.lua) (Light Sage)
- [oasis_sand.lua](lua/themes/oasis_sand.lua) (Light Oasis)

## Color Schemes & Screenshots

### Dark Mode

| Variant | Color Scheme | Screenshot |
| :--- | :--- | :--- |
| **Obsidian Vitreous** | ![Obsidian Vitreous Color Scheme](pics/colorschemes/luna_obsidian_vitreous.svg) | ![Obsidian Vitreous Screenshot](pics/screenshots/luna_obsidian_vitreous.png) |
| **Arctic Moss** | ![Arctic Moss Color Scheme](pics/colorschemes/luna_arctic_moss.svg) | ![Arctic Moss Screenshot](pics/screenshots/luna_arctic_moss.png) |
| **Sienna Earth** | ![Sienna Earth Color Scheme](pics/colorschemes/luna_sienna_earth.svg) | ![Sienna Earth Screenshot](pics/screenshots/zed_luna_sienna_earth.png) |

### Light Mode

| Variant | Color Scheme | Screenshot |
| :--- | :--- | :--- |
| **Alabaster Ink** | ![Alabaster Ink Color Scheme](pics/colorschemes/luna_alabaster_ink.svg) | ![Alabaster Ink Screenshot](pics/screenshots/zed_luna_alabaster_ink.png) |
| **Sage Mist** | ![Sage Mist Color Scheme](pics/colorschemes/luna_sage_mist.svg) | ![Sage Mist Screenshot](pics/screenshots/zed_luna_sage_mist.png) |
| **Oasis Sand** | ![Oasis Sand Color Scheme](pics/colorschemes/luna_oasis_sand.svg) | ![Oasis Sand Screenshot](pics/screenshots/zed_luna_oasis_sand.png) |

## Color Palette Reference

| Accent | 1. Obsidian | 2. Arctic | 3. Sienna | 4. Alabaster | 5. Sage | 6. Oasis |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Red** | #B87974 | #AD7575 | #B07972 | #5E312E | #593434 | #562E27 |
| **Orange** | #AF8563 | #A68066 | #A88368 | #5C3D27 | #593E2F | #4F3724 |
| **Yellow** | #A0956F | #9C8E70 | #9E9173 | #5F4D27 | #5E4D2F | #564926 |
| **Green** | #719471 | #6F8C6F | #788E6D | #2F442A | #2E4332 | #2E3D25 |
| **Cyan** | #639799 | #668F8E | #699196 | #274949 | #2F4846 | #264344 |
| **Blue** | #6485B1 | #5783A1 | #6981A9 | #1B3A58 | #1A3B51 | #193550 |
| **Purple** | #887FA9 | #827A9D | #8A7B9D | #3F3852 | #3D3A4F | #3B334A |
| **Magenta** | #A4799A | #987695 | #A1788E | #52344B | #4D374B | #4D3445 |

## License

MIT
