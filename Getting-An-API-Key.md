An API Key is a secret code of sorts that allows an application make calls to an API to perform actions, save, change, or get data from a central location. In the case of these gadgets, we need an API Key to retrieve Weather data from OpenWeatherMap.org.

### Creating an OpenWeatherMap.org Account
And OpenWeatherMap.org account is required to get an API key. To create an account, use the signup page provided by OpenWeatherMap.org. [https://home.openweathermap.org/users/sign_up](https://home.openweathermap.org/users/sign_up)

![](https://github.com/leonidasIIV/MinimalWeather/blob/master/Wiki/getting-your-api-key-1.png)

### Generating an API Key
Now that you have created your OpenWeatherMap.org account, we can proceed to generating an API key. To do this visit the API Key page provided by OpenWeatherMap.org. [https://home.openweathermap.org/api_keys](https://home.openweathermap.org/api_keys)

**NOTE:** It is strongly discouraged to use the Default API Key as it can not be revoked if is becomes public. You should **NEVER** give out your API key!

![](https://github.com/leonidasIIV/MinimalWeather/blob/master/Wiki/getting-your-api-key-2.png)

Now enter a name for the new API key and click the Generate button. A new API Key should appear on the left with a successful banner notification popping up.

![](https://github.com/leonidasIIV/MinimalWeather/blob/master/Wiki/getting-your-api-key-3.png)

### Configuring MinimalWeather to Use Your API Key
Now that we have an API Key ready to use, now we need to tell the MinimalWeather gadgets to use it. We do this by copying the API key, loading the GlobalSettings gadget, pasting the API key into the API KEY: box, and pressing enter. 

![](https://github.com/leonidasIIV/MinimalWeather/blob/master/Wiki/getting-you-location-information-3.png)

If everything went correctly, you should now see your API key in the API KEY: box of the GlobalSettings box. You should now be all set up and getting weather data.

**NOTE:** There may be a few second delay with getting weather data after setting an API Key in MinimalWeather. This is due to the API Key limits of 60 calls per minute and the resulting refresh rate of the source data of once per second.