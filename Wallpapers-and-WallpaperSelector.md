### WallSelect Script Overview

The ``WallSelect`` script provides a visual preview of selectable wallpapers located in each theme’s `walls` directory. Every one of the 18 themes contains its own wallpaper folder at:
`~/.config/bspwm/rices/**THEME**/walls`,
allowing each theme to include wallpapers tailored to its color scheme and aesthetic.

What makes this tool especially convenient is its automation. The first time you run WallSelect within a specific theme, it generates thumbnails for all images in that theme’s walls folder.

> [!important]
> The initial execution of the script in a theme might take 2–5 seconds, as it generates thumbnails for all wallpapers. After that, subsequent executions are instant.

**Why thumbnails?**

To ensure lightweight and consistent performance when rendering the selection menu. Since wallpapers can be large files (often exceeding 10MB) and come in various aspect ratios, displaying full-sized images would be inefficient and visually inconsistent.

You can freely **add**, **delete**, or **rename** images within a theme’s walls directory. The script automatically reflects these changes. This is possible because alongside each thumbnail, an `.md5` checksum file is created and used for cache validation. If the image changes (even if it keeps the same filename), the script detects it via the checksum and regenerates the corresponding thumbnail to keep the preview up to date.

**In summary:**
To update the wallpapers for a specific theme, simply modify the contents of:
`~/.config/bspwm/rices/THEME/walls`
Changes will be detected and applied automatically.