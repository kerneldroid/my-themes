# Tundra

Tundra is a high-contrast colorscheme family designed for the NvChad (Neovim) base46 theme manager, inspired by arctic nature.

## Why Tundra was created

Tundra is designed to correct functional visual legibility issues common in Neovim terminal setups:
- **Syntax Brightness Separation:** Standard themes often assign identical perceived lightness values to keywords and comments (e.g., blue and grey), reducing code readability. Tundra enforces a clear brightness separation.
- **Autocomplete Dropdown Legibility:** Improves completion menu (PmenuSel) legibility by replacing unreadable color overlays with a high-contrast bold text configuration on a soft background.
- **Highlight Isolation:** Prevents visual collisions by keeping the search highlights, active cursor lines, and line numbers in strictly non-overlapping color zones.

## Design Solution & Code Structure

- **Arctic Palette:** Uses natural, low-energy tones (cloudberry orange, pine green, basalt, and stone grey) to prevent eye fatigue.
- **NvChad base46 Integration:** Configured as custom themes located in [lua/themes/](lua/themes/):
  - [tundra_dark_hard.lua](lua/themes/tundra_dark_hard.lua)
  - [tundra_dark_normal.lua](lua/themes/tundra_dark_normal.lua)
  - [tundra_dark_soft.lua](lua/themes/tundra_dark_soft.lua)
  - [tundra_light_hard.lua](lua/themes/tundra_light_hard.lua)
  - [tundra_light_normal.lua](lua/themes/tundra_light_normal.lua)
  - [tundra_light_soft.lua](lua/themes/tundra_light_soft.lua)

## Color Schemes & Screenshots

| Contrast | Dark Mode | Light Mode |
| :--- | :--- | :--- |
| **Hard** | **Color Scheme:**<br>![Dark Hard Color Scheme](pics/colorschemes/thundra_dark_hard.svg)<br>**Screenshot:**<br>![Hard Dark](pics/screenshots/zed_thundra_darkhard.png) | **Color Scheme:**<br>![Light Hard Color Scheme](pics/colorschemes/thundra_light_hard.svg)<br>**Screenshot:**<br>![Hard Light](pics/screenshots/zed_thundra_lighthard.png) |
| **Normal** | **Color Scheme:**<br>![Normal Dark Color Scheme](pics/colorschemes/thundra_dark_normal.svg)<br>**Screenshot:**<br>![Normal Dark](pics/screenshots/zed_thundra_darknormal.png) | **Color Scheme:**<br>![Normal Light Color Scheme](pics/colorschemes/thundra_light_normal.svg)<br>**Screenshot:**<br>![Normal Light](pics/screenshots/zed_thundra_lightnormal.png) |
| **Soft** | **Color Scheme:**<br>![Soft Dark Color Scheme](pics/colorschemes/thundra_dark_soft.svg)<br>**Screenshot:**<br>![Soft Dark](pics/screenshots/zed_thundra_darksoft.png) | **Color Scheme:**<br>![Soft Light Color Scheme](pics/colorschemes/thundra_light_soft.svg)<br>**Screenshot:**<br>![Soft Light](pics/screenshots/zed_thundra_lightsoft.png) |

## License

MIT
