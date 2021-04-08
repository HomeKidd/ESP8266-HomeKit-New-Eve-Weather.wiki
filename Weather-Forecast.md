# Zambretti Forecaster

Using only barometric pressure data, the season _(summer and winter only)_ and wind direction the weather conditions can be predicted using the [Zambretti](https://github.com/HomeKidd/ESP8266-HomeKit-New-Eve-Weather/raw/main/images/zambretti-weather-forecastere.pdf) formula. Zambretti can predict weather for the next 12 hour with 94% accuracy in the northern hemisphere 😄 

Sadly _(or currently?)_ Eve Weather can display only 4 weather conditions _(sunny, sunny/cloudy, rain, rain/wind)_ but the Zambretti Forecaster has [26 conditions](http://www.truganinaweather.com/projects/zambretti-forecaster-project.htm). All the weather conditions are displayed on the OLED screen with both text and icons! 😄 

To predict the upcoming weather conditions, the **Zambretti formula needs at least 1 hour barometric pressure data**, until theres not enough data, it will show an error message on the screen and the Eve app will not display any weather icons! Collecting enough data may take up to 1 hour!