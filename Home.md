# rtl433TemperatureTracking

## About
rtl433Temparature tracking is a simple set of python scripts that gathers temperature data from various sources and saves them to a mysql database. 
Currently implemented sources are a set of AcuRite Wireless Indoor Outdoor Temperature and Humidity Sensors (model 06002M) as well as local weather data from OpenWeatherMap.Org apis. This project uses [rtl433](https://github.com/merbanan/rtl_433/wiki) to decode the temperature and humidity data from the sensors. 
