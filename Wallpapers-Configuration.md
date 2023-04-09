In my configuration, each theme has its own wallpapers and a random one is loaded every time you enter or change a theme.
For each theme, you can add or remove wallpapers just by adding or deleting your wallpapers in **HOME/.config/bspwm/rices/Theme name/walls/**. That directory contains the image files that will serve as wallpapers.

The application that is used is FEH

Supported file types include almost all, jpeg, png, webp, tiff, bmp, and animated gifs are supported, but only the first frame will be displayed.

# I don't want the random wallpaper feature.

If you don't want this feature and want to set your own wallpaper for all themes, you need to edit the _bspwmrc_ file located in **HOME/.config/bspwm/**

Comment or delete line 127 and add your own.

With Feh:
`feh --no-fehbg --bg-fill PATH/TO/IMAGE`

With Nitrogen
`nitrogen --restore &`