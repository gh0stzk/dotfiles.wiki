**Update: On April 19, 2023, I updated my dotfiles. Now the default backend in the picom configuration is "glx"**

The most likely cause for this behavior is the picom configuration.
We all have different hardware, different graphics drivers, etc etc.

I tested my dotfiles on 3 different machines, with high-end, mid-range and low-end hardware.

On modern and mid-range hardware the best working backend is "glx" on low end hardware the best working is "xrender".

My dotfiles use the ~~xrender~~ glx backend by default.

***

But if you have been experiencing high ram consumption and/or CPU usage, you should try changing the backend used.

To do this open the picom.conf file located at `HOME/.config/bspwm/src/config/`

![ShoT_2023-04-15-10-44-07_1600x900](https://user-images.githubusercontent.com/67278339/232267995-80eb1d37-31ad-431b-9e90-e14eb669df21.png)

Change backend = "" for xrender, glx or egl 

`backend = "xrender"` for example.

Save the settings and restart your pc.

***

If you are on an virtual machine, be sure you configure your hardware accelerarion properly and change the picom backend to xrender.

***

There are many options that you can change in the picom.conf file, I left the most generic ones active and by default functional for all or the vast majority.

But you must test your configuration and adapt it to your hardware and needs.
The dotfiles are just a starting point.

Links:

[Picom Releases and changelog](https://github.com/yshui/picom/releases)

[Issue related to high ram usage](https://github.com/yshui/picom/issues/962#issuecomment-1339902325)

[Picom config sample with all options with explications.](https://github.com/yshui/picom/blob/next/picom.sample.conf)