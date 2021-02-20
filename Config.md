Here is a summary of the plugin's configuration file and the default values.

```yaml
# if true, the config will be autosaved
config-autosave: true

# the number of ticks between config autosaves (int > 1200)
config-autosave-period: 24000

# the openweathermap.org api key
weather-api-key: ""

# the number of ticks between weather updates (int > 1200)
weather-fetch-period: 1200

# the affected worlds and their settings profile
worlds:
  world: default

# the plugin's settings profiles
settings:
  default:
    # whether or not to enable world gametime sync
    sync-time: true
    
    # the iso date-time for time zero
    time-zero: "1-01-01T00:00:00"
    
    # the daytime offset from real life
    time-offset: 0
    
    # the speed multiplier from real life
    time-speed: 1.0
    
    # whether or not to enable world weather sync
    sync-weather: false
    
    # the <city name>[, <country>] for weather sync
    weather-city: ""
```