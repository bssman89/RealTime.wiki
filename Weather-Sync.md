The weather city has to be in the form wanted by [Open Weather Map](https://openweathermap.org/current).
If the country has to be specified, it should be a 
[two letter abbreviation](https://en.wikipedia.org/wiki/List_of_ISO_3166_country_codes)
separated by a comma with no space. For example: `London,UK`

If you do not enter a city name that Open Weather Map recognizes,
it will fail silently and print an IO warning to console. 
You should use `/realtime fetchweather` to check that a block of JSON weather data has been acquired. 
If the result is an empty string, you may need to adjust your city name input.
