You can choose one of the 4 options that exist to set your wallpaper.

- **Theme:** Will load a random image from the `~/.config/bspwm/rices/rice you are in/Walls` directory.
There you can add or delete the images you want as you wish.

- **CustomDir:** Same as the Theme option but you can choose the directory from which the image will be loaded at random.

- **CustomImage:** You can select an image and it will not change even if you restart, whenever you return to that theme, that image will prevail.

- **AnimatedWall:** You can choose a video or gif to set as wallpaper. There are only three file types that you can select for this action (mp4, mkv, gif)

Supported file types for not animated walls include almost all, jpeg, png, webp, tiff, bmp.

The wallpapers are in webp format because I don't want the repository to be too heavy. I Added the packages libwebp and webp-pixbuf-loader to the dependencies in order for your file browser (in my case thunar) to be able to display the thumbnails. However, you can add more wallpapers in the format you want "jpg, png etc..."

### Change wallpaper engine

There are 2 ways to do it.

Manually by editing the file `~/.config/bspwm/rices/theme you are in/theme-config.bash` change the ENGINE variable for one of the 4 options, and if necessary, write the path to the desired directory or image in the respective variables.

![Shot-2024-12-12-081333](https://github.com/user-attachments/assets/6fbebe77-fc05-4347-afee-f8ac9cb7393b)

Or you can use my RiceEditor app to change it and apply on the fly your changes.

![Shot-2024-12-12-075313](https://github.com/user-attachments/assets/f7848b84-0895-4d25-9791-315c74eeb223)

If you do it manually you will have to restart bspwm with `super + alt + r` or change the theme and return to the same theme again.

The changes are per theme, in each theme, you can have a different engine. That is, in one theme you can have an image without it changing, in another theme you can have an animated wallpaper, in another you can have a random image from the directory that you decide, etc..