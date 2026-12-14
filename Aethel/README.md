# Aethel

Aethel is a colorscheme family designed for the NvChad (Neovim) base46 theme manager, formulated to mitigate digital eye strain (DES) and prevent focus fatigue.

## Why Aethel was created

Traditional coding themes ignore human visual physiology, causing fatigue:
- **Halation & Glare:** High contrast (e.g., `#000000` / `#ffffff`) causes pupil dilation strain and visual halation (glowing character edges), forcing the ciliary muscle to constantly refocus.
- **Spectral Accommodation:** Highly saturated red and blue focus at different depths on the retina. Displaying them next to each other triggers micro-oscillations of the eye lens to maintain focus.
- **Perceptual Brightness Inconsistency:** HSL/RGB models use mathematical lightness rather than human color perception. Identical lightness values across different hues are perceived at highly uneven brightness levels, creating visual distractions.

## Design Solution & Code Structure

Aethel resolves these issues using perceptually uniform space settings:
- **OKLCH Uniformity:** Built in the OKLCH space to maintain constant perceived lightness ($L$) across active syntax hues.
- **Chroma Caps:** Caps saturation/chroma ($C$) at $0.08 - 0.10$ to lower photoreceptor fatigue.
- **No Extreme Value Thresholds:** Excludes pure black and pure white.
- **NvChad base46 Integration:** Configured as custom themes located in [lua/themes/](lua/themes/):
  - [aethel_dark_hard.lua](lua/themes/aethel_dark_hard.lua)
  - [aethel_dark_medium.lua](lua/themes/aethel_dark_medium.lua)
  - [aethel_dark_soft.lua](lua/themes/aethel_dark_soft.lua)
  - [aethel_light_hard.lua](lua/themes/aethel_light_hard.lua)
  - [aethel_light_medium.lua](lua/themes/aethel_light_medium.lua)
  - [aethel_light_soft.lua](lua/themes/aethel_light_soft.lua)

## Color Schemes & Screenshots

| Contrast | Dark Mode | Light Mode |
| :--- | :--- | :--- |
| **Hard** | **Color Scheme:**<br>![Dark Hard Color Scheme](pics/colorschemes/aethel_dark_hard.svg)<br>**Screenshot:**<br>![Hard Dark](pics/screenshots/zed_aethel_darkhard.png) | **Color Scheme:**<br>![Light Hard Color Scheme](pics/colorschemes/aethel_light_hard.svg)<br>**Screenshot:**<br>![Hard Light](pics/screenshots/zed_aethel_lighthard.png) |
| **Medium** | **Color Scheme:**<br>![Medium Dark Color Scheme](pics/colorschemes/aethel_dark_medium.svg)<br>**Screenshot:**<br>![Medium Dark](pics/screenshots/zed_aethel_darkmedium.png) | **Color Scheme:**<br>![Medium Light Color Scheme](pics/colorschemes/aethel_light_medium.svg)<br>**Screenshot:**<br>![Medium Light](pics/screenshots/zed_aethel_lightmedium.png) |
| **Soft** | **Color Scheme:**<br>![Soft Dark Color Scheme](pics/colorschemes/aethel_dark_soft.svg)<br>**Screenshot:**<br>![Soft Dark](pics/screenshots/zed_aethel_darksoft.png) | **Color Scheme:**<br>![Soft Light Color Scheme](pics/colorschemes/aethel_light_soft.svg)<br>**Screenshot:**<br>![Soft Light](pics/screenshots/zed_aethel_lightsoft.png) |

## License

MIT
