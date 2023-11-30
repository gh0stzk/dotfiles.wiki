By default my dotfiles load a random wallpaper depending on the theme you are on.

# Add more wallpapers

If you want to add more wallpapers to a certain theme, just add them to the corresponding folder which would be **~/.config/bspwm/rices/_THEMENAME_/walls/**

This will allow the new wallpapers you added to be randomly selected.

# No random wallpaper

If you do not want to use the random wallpaper functionality and leave the one you choose permanently, you will need to edit the bspwmrc file located in **~/.config/bspwm/_bspwmrc_**

Look for this part of the code

```bash
# Set random wallpaper for actual rice
feh -z --no-fehbg --bg-fill ${rice_dir}/walls
```

Change it to:

```bash
feh --no-fehbg --bg-fill path/to/your/wallpaper
```

If you do not want to use the feh program, another widely used program is nitrogen, and the command to edit instead of feh would be:

```bash
nitrogen --restore &
```

You can use the program of your choice, but add the corresponding command.

_Note: nitrogen also has the functionality to choose a random wallpaper, if you want to use it instead of feh_
