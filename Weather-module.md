In my dotfiles, there is a weather module for polybar, "It is available but not in all themes I added it by default, you will need to add it"

![ShoT_2023-04-09-09-30-28_1600x900](https://user-images.githubusercontent.com/67278339/230781927-36e561c9-2726-4df2-ab73-69279bad0aa9.png)

And also, as in the z0mbi3 theme, an informative weather widget is available.

![ShoT_2023-04-09-09-32-42_1600x900](https://user-images.githubusercontent.com/67278339/230782073-fce691ef-f807-4814-927d-229920b4556a.png)

To set your country/city you need to edit the **Weather** file, located at _HOME/.config/bspwm/scripts/Weather_ 

![ShoT_2023-04-09-09-35-19_1600x900](https://user-images.githubusercontent.com/67278339/230782226-a0acdacd-0f07-432c-88c4-bfda285938ac.png)

On line 12 edit the name of your country or city. Find your city/country in [openweathermap.org](https://openweathermap.org/)

![ShoT_2023-04-09-09-44-35_1600x900](https://user-images.githubusercontent.com/67278339/230782766-6ab88ea9-ba0f-41cd-9048-96b680d820df.png)

Try to put the name exactly as it appears in openweather. In the example of the image I have to put **Cabo San Lucas, MX**


This step is not necessary but you should generate your _own api key_. The one that is being used works and should not fail, but I created it using a temporary email and maybe one day they will delete it or something will happen, besides that it is the one that everyone with my dotfiles is using.

To obtain your own from this link [openweathermap.org/api_keys](https://home.openweathermap.org/api_keys)

You will need to register, once this is done, you will see in your openweather panel your api key, copy it and replace it in line **11** of the Weather file.

![ShoT_2023-04-09-10-09-58_1600x900](https://user-images.githubusercontent.com/67278339/230783824-09dbc8e7-99e7-4573-afa2-6c69799a24d6.png)
