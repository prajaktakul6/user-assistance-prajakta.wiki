This is a Weather Forecast Example Using JSON 

|Element|Description|Type|Notes|Required|
|-------|-----------|----|-----|--------|
|longitude|To identify user location|Number|Float|Required|
|latitude|To identify user location|Number|Float|Required|
|Forecasts|Weather forecast|Array of daily forecast objects|Required|
|&nbsp; &nbsp; date |date of the forecast|String|YYYY/MM/DD|Required|
|&nbsp; &nbsp; description|description of the weather|String|Valid values: Sunny, Rainy, Cloudy, Windy|Required|
|&nbsp; &nbsp; MaxTemp|Maximum temperature of the day|Number|In Celsius|Required|
|&nbsp; &nbsp; MinTemp|Minimum temperature of the day|Number|In Celsius|Required|
|&nbsp; &nbsp; Windspeed|Windspeed for the given day|String|In km/hr|Required|
|&nbsp; &nbsp; Danger|True if the weather conditions are dangerous; otherwise False|Boolean|Required|
