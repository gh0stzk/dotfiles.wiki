# Weather Configuration

All Polybar configurations include a module for displaying the weather in your local area. Depending on the theme, the module may be enabled by default or disabled.

If you want to enable the weather module in a theme where it is not enabled by default, follow these steps:

1. Open the configuration file located at `~/.config/bspwm/rices/-Active theme-/config.ini`.

2. Find the section where the active modules are defined and add `weather` (without quotes) to the section where you want it to appear.

There are three available sections:

* `modules-left`
* `modules-center`
* `modules-right`

Choose where you want the weather information to be displayed and simply add the `weather` module.

For example, in the **Emilia** theme:

<img width="763" height="148" alt="Shot-2026-08-24-101302" src="https://github.com/user-attachments/assets/71273387-92f8-431c-8587-7d587454c46c" />

And that's it. The weather module is now enabled.

## Configuration

The weather script has three different ways of determining your location.

### 1. Open the Weather script

Open the following file:

`~/.config/bspwm/bin/Weather`

### 2. Specify your city

The first option is to manually specify your city.

To make sure you enter the city name correctly, open your browser and go to [OpenWeather](https://openweathermap.org). Start typing the name of your city in the search bar.

<img width="793" height="413" alt="Shot-2026-08-24-101558" src="https://github.com/user-attachments/assets/bd28b979-a54f-4f6a-befb-fb1986494383" />

If your city appears as the first result, use its name exactly as displayed. For example, in my case, it is `Mexico City`.

Then enter the city name in the `CITY` variable:

```bash
CITY="Mexico City"
```

The `CITY` variable has the **highest priority**, so if it contains a value, the script will use it instead of the other location methods.

### 3. Specify your coordinates

Sometimes specifying only your city may not provide the most accurate location, especially if you live outside the city center.

In that case, you can specify your exact coordinates.

There are several ways to obtain your coordinates, but since the script uses OpenWeather, you can get them directly from the same website.

Search for your exact locality in the OpenWeather search bar, just as you did when looking up your city. OpenWeather will display the coordinates for the selected location.

For example, when searching for **Mexico City**, the coordinates shown are:

`19.43, -99.13`

The first value is the **latitude**, and the second value is the **longitude**.

Enter them in the corresponding variables:

```bash
MANUAL_LAT="19.43"
MANUAL_LON="-99.13"
```

These variables are only used when `CITY` is left empty. They take priority over automatic location detection.

### 4. Automatic location detection

The third option is to leave all three variables empty:

```bash
CITY=""
MANUAL_LAT=""
MANUAL_LON=""
```

The script will then attempt to detect your location automatically.

In many cases, this is all you need to do — no configuration changes are required.

### Location Priority

The script uses the following priority order when determining your location:

1. **`CITY`** — manually specified city
2. **`MANUAL_LAT` / `MANUAL_LON`** — manually specified coordinates
3. **Automatic location detection** — used when the previous options are not configured

This means that if `CITY` is set, the script will always use it regardless of whether manual coordinates or automatic location detection are available.

## Checking Your Location

If you want to verify that the script is detecting the correct location, open a terminal and run:

```bash
Weather city
```

The script will display the detected city, allowing you to verify that the location is correct.